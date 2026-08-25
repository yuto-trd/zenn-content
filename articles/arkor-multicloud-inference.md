---
title: "複数の GPU 基盤を一つの推論 API に束ねる"
emoji: "🪐"
type: "tech"
topics: ["LLM", "MLOps", "AWS", "Runpod", "vLLM"]
published: false
publication_name: "romanark"
---

# 複数のクラウドにまたがる GPU 推論基盤

LLM の推論基盤では、必要な GPU を必要な時間だけ確保できるとは限りません。
リージョンごとの在庫や Spot インスタンスの中断により、利用できる GPU は時間とともに変わります。
さらに、モデルのロード時間と外向き通信費も配置先ごとに異なり、推論先ごとの運用特性は一様ではありません。

Arkor では、Runpod の Endpoint、AWS EKS の推論サーバー、それ以外の GPU ワーカー群を、一つの公開 API から同じ形式で呼び出せるようにしています。
モデルごとに登録した候補を順番に試し、特定の推論先の過負荷や障害が API 全体へ波及しにくくなるようにしています。

## 制御面と実行面の分離

複数の推論先を束ねるには、HTTP を中継するだけでは足りません。
モデルの解決、候補の正常性、認証、利用量も一貫して管理する必要があるからです。

そのため、この実装では推論基盤を **制御面**と**実行面**に分けています。
制御面ではモデルと候補の対応、稼働状態、利用量を管理し、実行面ではプロバイダーごとの推論サーバーを動かします。

![複数の GPU 基盤を束ねる推論経路](/images/arkor-multicloud-inference/architecture.png)

公開ゲートウェイは、推論リクエストを制御面へ転送します。
制御面はモデルに対応する候補を読み出し、リクエストを処理できる推論先へ転送します。
このため、制御面も推論のホットパスに含まれます。

GPU の起動とオートスケールは、Runpod、AWS 上の Kubernetes、Haru などの実行基盤が担います。
これに対して、制御面はリクエストをどの実行先へ送るかを判断します。
制御面は、上流が応答ヘッダーを返す前に起きたタイムアウトやエラーを検出し、必要なら次の候補へ切り替えます。

## 順序付きのプロバイダー候補

モデルごとの推論エンドポイントには、**プロバイダー候補**を優先順に登録します。
各候補にはプロバイダー固有の接続設定があり、リストの先頭を通常の実行先、それ以降をフォールバック先として扱います。

候補の優先順位は運用者が決めます。
現在の実装では、GPU 単価やコールドスタート時間から候補を採点し、リクエストごとに並べ替えることはしません。
その代わり、制御面は登録順を保ったまま、リクエストを処理できない候補をスキップします。

制御面は、API 形式、LoRA 対応、ツール呼び出しの設定、正常性を候補ごとに確認します。
最近のリクエスト結果から `down` と判定された候補には転送しません。
ネットワークエラー、タイムアウト、過負荷を示すステータス、5xx を受け取ると、制御面は次の候補を試します。
入力不備を示す 4xx はクライアントへ返します。

設定不備や認証情報の不足は、推論先の障害とは分けて扱います。
推論先へ到達していない失敗まで正常性の低下として記録すると、設定を直した後も健全な候補が除外され続けるからです。

## 複数クラウドへの配置

プロバイダー候補の中には、複数のクラウドにまたがるものもあります。
複数クラウド上の GPU ワーカー群へは、Haru という管理コンポーネントを介して推論リクエストを送ります。
制御面から見ると、この GPU ワーカー群は一つの推論先です。
稼働中のワーカー（Active）と待機中のワーカー（Standby）の状態は、このコンポーネントが管理します。
GPU 資源は SkyPilot を通じて AWS または Google Cloud から確保します。
起動した推論サービスの正常性監視、オートスケール、負荷分散には SkyServe を使います。
制御面は Haru 側の GPU ワーカー群を指定するだけで、実際に選ばれたクラウド、リージョン、GPU 型には関与しません。

Google Cloud のネイティブな推論プロバイダーは現行実装に含まれないため、Google Cloud への配置は Haru を経由します。

一方、AWS には Haru を経由しない EKS 上の vLLM もあります。
この構成では、Terraform がネットワーク、EKS、内部ロードバランサー、API Gateway を管理します。
モデルごとのワーカーは Helm で配置します。

## Runpod Serverless のスケーリングとキャッシュ

クラウドの選択を Haru に委ねる経路とは別に、Runpod Serverless の Load Balancing Endpoint から vLLM の HTTP サーバーを公開しています。
最小および最大ワーカー数、アイドルタイムアウト、スケーラーは Runpod 側で設定します。
最小ワーカー数を 0 にすると待機中の費用は下がりますが、最初のリクエストにはワーカーの起動時間とモデルの読み込み時間が加わります。
Cached Models を使うと、コンテナ起動時にモデルを取得する時間を短縮できます。
制御面はコールドスタートの待ち時間をリクエストごとのタイムアウトで制限し、応答ヘッダーを受け取れなければ次の候補へ切り替えます。

Runpod 向けの実行イメージは、vLLM と LoRA アダプタの動的ロード機能を備えています。
そのイメージを使う Template と Endpoint は Runpod 側で作成し、発行された Endpoint ID を候補の接続設定へ登録します。
制御面は作成済みの Endpoint へ接続するだけで、Template と Endpoint のライフサイクルには関与しません。

Endpoint への接続には Runpod API キーを使います。
このキーは公開 API の認証情報とは分けて管理し、接続設定やログには記録しません。

## ベースモデルと LoRA アダプタの配置

複数の基盤を使うと、コンテナイメージを統一するだけでは足りません。
数十 GB のベースモデルと、学習結果ごとに増える LoRA アダプタの配置方法が、起動時間と通信費を左右します。

ベースモデルの取得方法は実行基盤ごとに異なります。
Runpod のワーカーは、Cached Models が利用できればそのキャッシュを使い、利用できなければコンテナディスクへフォールバックします。
AWS では S3 に置いたモデルをワーカーから読み込めます。
複数クラウド上の GPU ワーカー群では、Haru がモデルを配置します。

LoRA アダプタは非公開のオブジェクトストレージへ保存します。
Runpod と AWS のワーカーは制御面へ問い合わせて必要なファイルを特定し、ローカルへ取得してから vLLM へ動的に読み込みます。
読み込み済みのアダプタはワーカー内の上限付き LRU キャッシュに保持し、上限に達した場合は最も長く使われていないアダプタをアンロードします。

Runpod と AWS の vLLM ワーカーは、この仕組みを共有しています。

## 配置先に依存しない公開 API

クライアントが呼ぶ URL は、プロバイダーを切り替えても変えません。
`<deployment>.arkor.app/v1/chat/completions` のようなデプロイごとの URL を固定の入口とし、制御面が稼働可能な候補へ転送します。

推論ディスパッチは、リクエストの API 形式、LoRA 対応、ツール呼び出しの設定、稼働状態を基に候補を切り替えます。
候補が稼働中でも、リクエストに必要な機能を処理できなければ、その候補には転送しません。
この判定による切り替えが有効なのは、上流から応答ヘッダーを受け取る前までです。

ストリーミング開始後は、別の候補へ安全に切り替えられません。
一部のトークンをクライアントへ返した後で別の候補へ再送すると、出力の重複や不整合が起きます。
それ以降に接続が切れた場合は、別の候補へ再送せずエラーとして終了します。

### 公開 API と実行基盤の認証

公開 API の認証情報と、実行基盤へ接続するための認証情報は分けて管理します。
AWS のワーカー認証には OIDC、Runpod には API キー、Haru には専用のトークンを使います。
これらの認証情報はクライアントへ公開しません。

## 制御面と実行基盤の境界

GPU の在庫、課金方式、認証、永続ボリュームは、プロバイダーごとに異なります。
制御面はこれらの違いを接続部分に残します。
無理に共通化すると、障害が起きたプロバイダーと原因を判別しにくくなるからです。

一方、制御面は公開 API、デプロイ認証、モデル解決、順序付きフェイルオーバー、利用量を統一します。
GPU のプロビジョニング、オートスケール、ベースモデルのキャッシュは、Runpod、AWS、Haru の各実行基盤に残します。

この境界によって、AWS EKS、Runpod の GPU Endpoint、Haru の GPU ワーカー群を、同じ公開 API の異なる実行先として扱えます。

## 参考資料

- [Haru](https://github.com/arkorlab/haru)
- [SkyServe: Serving AI models on any infra](https://docs.skypilot.ai/en/latest/serving/sky-serve.html)
- [SkyServe Spot Policy](https://docs.skypilot.ai/en/latest/serving/spot-policy.html)
- [Runpod Serverless Load Balancing](https://docs.runpod.io/serverless/load-balancing/overview)
- [Runpod Serverless endpoint configuration](https://docs.runpod.io/serverless/endpoints/endpoint-configurations)
- [Runpod Serverless model caching](https://docs.runpod.io/serverless/endpoints/model-caching)
- [Amazon API Gateway response streaming](https://docs.aws.amazon.com/apigateway/latest/developerguide/response-transfer-mode.html)
- [vLLM OpenAI-Compatible Server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/)
