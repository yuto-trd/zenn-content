---
title: "Arkorのマルチクラウド推論基盤：GCP、AWS、Runpodをどう束ねるか"
emoji: "🪐"
type: "tech"
topics: ["LLM", "MLOps", "GCP", "AWS", "Runpod"]
published: false
publication_name: "romanark"
---

# GPU を一つのクラウドに固定しない

LLM の推論基盤では、必要な GPU を必要な時間だけ確保できるとは限りません。
リージョンごとの在庫、Spot の中断、モデルロードの時間、外向き通信費が配置先ごとに異なるためです。

Arkor は GCP、AWS、Runpod に推論ワークロードを配置し、公開エンドポイントから同じ形式で呼び出せるようにしています。
単一のプロバイダーへ固定せず、モデルの要件と各配置先の状態から実行先を選びます。

この記事で扱うのは、この稼働中の**マルチクラウド推論基盤**を成立させる設計です。
Modal はまだ推論先として稼働していないため、Modal の節だけは追加構想として分けて説明します。

## 制御面と実行面を分ける

マルチクラウド推論基盤は、一回の API 呼び出しでクラウドを起動するだけの機能ではありません。
外部 API のタイムアウトや再試行をまたいで望ましい状態へ収束させる、継続的な調整処理です。

そのため、Arkor を **制御面**と**実行面**に分けます。
制御面は要求、配置判断、状態、利用量を所有し、実行面は vLLM を動かして推論を返します。

```mermaid
flowchart LR
    Client[SDK / OpenAI互換クライアント] --> Gateway[Arkorの公開エンドポイント]
    Gateway --> Router[推論ルーター]
    Router --> Catalog[(Serveカタログ)]
    Router --> GCP[GCP上のvLLM]
    Router --> AWS[AWS上のvLLM]
    Router --> Runpod[Runpod LB]
    Router -. 構想 .-> Modal[Modal Endpoint]

    API[Arkorの管理API] --> Controller[配置制御]
    Controller --> Decision[配置判定]
    Decision --> Catalog
    Controller --> Providers[各プロバイダーとの接続]
    Providers --> GCP
    Providers --> AWS
    Providers --> Runpod
    Providers -. 構想 .-> Modal
    GCP --> Telemetry[Health / Usage / Cost]
    AWS --> Telemetry
    Runpod --> Telemetry
    Modal -.-> Telemetry
    Telemetry --> Controller
```

推論リクエストのたびに制御面へ問い合わせる設計にはしません。
制御面が一時的に停止しても、すでに準備できた実行面は推論を続けられる必要があるからです。
制御面は署名付きのルーティングスナップショットをエッジへ配布し、エッジは短時間キャッシュしたスナップショットから候補を選びます。

この分離により、デプロイ操作の遅延と推論リクエストの遅延も混ざりません。
数分かかる GPU の起動は配置制御が処理し、トークン生成中のストリームは推論ルーターと実行面だけで完結します。

## 配置判断は価格表だけでは決まらない

配置先は、候補を安い順に並べるだけでは決められません。
GPU の表示価格が安くても、在庫がなく起動できない、重みの取得に時間がかかる、要求されたリージョンから遠い、ツール呼び出しを提供できない、といった候補は Serve 要求を満たさないからです。

配置判断は二段階に分けます。

最初に、契約を満たさない候補を除外します。
GPU メモリ、モデルライセンス、データ所在地、対応方言、LoRA の動的ロード、認証方式、リージョンがこの段階の条件です。

次に、残った候補へスコアを付けます。

```text
score =
    predicted_cost
  + cold_start_penalty
  + latency_penalty
  + interruption_risk
  + recent_failure_penalty
  + carbon_or_policy_penalty
```

`predicted_cost` には GPU 単価だけでなく、最小稼働時間、ボリューム、外向き通信、待機レプリカを含めます。
`cold_start_penalty` は固定値にせず、モデル、イメージ、リージョン、キャッシュ状態ごとの実測値から更新します。
この仕組みなら、定価が少し高くてもモデルがキャッシュ済みの Runpod Endpoint が、未キャッシュの安価な VM より先に選ばれる場合があります。

障害時も、失敗したプロバイダーを永久に除外しません。
最近の起動失敗率と回復確認を記録し、正常性を確認できた配置先を候補へ戻します。
一時的な容量不足と、無効なイメージや認証設定を同じ再試行ループへ入れないことも必要です。

## GCP と AWS の共通層

GCP と AWS には、それぞれ優れたネイティブ機能があります。
しかし、Arkor が両クラウドの VM、Kubernetes、ロードバランサー、オートスケーラーを個別に実装すると、プロバイダー差分が制御面へ漏れ続けます。

そこで、GCP と AWS の上には SkyPilot と SkyServe を置きます。
Arkor から見ると、AWS と GCP は別々のデプロイ API ではなく、SkyPilot に渡す配置候補になります。

SkyServe のサービス定義では、起動コマンド、公開ポート、readiness probe、最小および最大レプリカ、レプリカ当たりの目標 QPS を一つの YAML に記述できます。
`resources.any_of` を使えば AWS と GCP を候補にし、Spot が得られないときだけオンデマンドへ戻す `dynamic_ondemand_fallback` も指定できます。

```yaml
resources:
  any_of:
    - infra: gcp
      accelerators: L4:1
    - infra: aws
      accelerators: L4:1
  ports: 8000
  use_spot: true

service:
  readiness_probe:
    path: /v1/models
    initial_delay_seconds: 900
  replica_policy:
    min_replicas: 1
    max_replicas: 6
    target_qps_per_replica: 4
    dynamic_ondemand_fallback: true

run: |
  vllm serve "$MODEL_ID" \
    --host 0.0.0.0 \
    --port 8000
```

ただし、SkyServe を採用すればクラウド差分が消えるわけではありません。
IAM、ネットワーク境界、重みの保管先、外向き通信の料金、GPU 在庫はクラウドごとに残ります。
Arkor は SkyServe のサービス状態だけでなく、実際に選ばれたクラウド、リージョン、GPU 型、Spot の使用有無を配置記録へ保存します。

ただし、すべてのワークロードを SkyServe に寄せる必要はありません。
一定量のトラフィックが続くモデルは AWS または GCP の専用 Kubernetes クラスターで常時稼働させ、需要変動の大きいモデルだけを SkyServe で増減させる構成も選べます。
マルチクラウド推論基盤は実装方式を一つに固定せず、どちらも同じ Serve 配置として扱います。

## Runpod は短い経路として使う

Runpod は、GPU 推論を素早く立ち上げる経路に向いています。
Load Balancing 型の Serverless Endpoint は HTTP サーバーをそのまま公開でき、最小および最大ワーカー数、アイドルタイムアウト、スケーラーを設定できます。
Network Volume やモデルキャッシュを使えば、コンテナ起動のたびに重みを取得する時間も減らせます。

Runpod 向けの実行イメージには、vLLM と LoRA アダプタの動的ロード機能を含めます。
Arkor はそのイメージから Template と Endpoint を作成し、発行された Endpoint ID を Serve 配置へ結び付けます。
これにより、開発者が作成済み Endpoint ID を Arkor へ手入力する工程をなくせます。

Runpod 経路では静的な Endpoint Key が残ります。
AWS や GCP のワークロード ID と同じ安全性を持つと説明することはできません。
キーは配置ごとに分け、Arkor のシークレット保管領域から実行時に参照し、ログ、データベース、ルーティングスナップショットには含めません。

最小ワーカー数を 0 にすると費用は下がりますが、最初の利用者がモデルロードを待ちます。
そのため、単なる「Runpod が利用可能」という判定ではなく、Endpoint のキャッシュ状態と予測コールドスタートも判断材料にします。

## Modal を追加する場合の境界

Modal は現在の推論先には含まれていません。
追加する場合は、一回で終了する Function ではなく、長いストリームと同時リクエストを処理する推論サービスとして接続する必要があります。

Modal では、`@modal.web_server` または `@app.server` で vLLM の HTTP サーバーを公開できます。
GPU、`min_containers`、コンテナ当たりの目標並行数、`scaledown_window` を宣言し、Hugging Face と vLLM のキャッシュを Volume に置く構成が候補になります。
モデルごとに Volume とリビジョンを固定すれば、コンテナを増やしたときに異なる重みを読むことも防ぎやすくなります。

接続時の論点は、スケールゼロからの起動時間と、既存の公開 URL を変えずに Modal へ切り替えられるかの二点です。
Volume に重みがあっても vLLM の初期化時間は残るため、リクエスト量だけで配置先を決めることはできません。

## 重みと LoRA アダプタをどう運ぶか

複数の基盤を使うと、コンテナイメージを統一するだけでは足りません。
数十 GB のベースモデルと、利用者ごとに増える LoRA アダプタの配置方法が起動時間と通信費を左右します。

ベースモデルは、内容アドレスで識別します。
Hugging Face のモデル名だけでなく、解決済みリビジョンとファイル集合のダイジェストを Serve 配置へ記録します。
同じ表示名が後から更新されても、稼働中のレプリカが別の重みへ変わらないためです。

実体は各基盤に近いキャッシュへ複製します。
AWS では S3、GCP では GCS、Runpod では Cached Models または Network Volume を使います。
Modal を追加する場合は Volume が対応するキャッシュ層になります。
Arkor が重みを転送し、複製先のダイジェストを検証してからトラフィックを流します。

LoRA アダプタはベースモデルより小さいため、全件を事前複製する必要はありません。
署名付きの短命 URL から必要時に取得し、ワーカー内の上限付き LRU キャッシュへ載せます。
ただし、取得元の障害時に別レプリカへ切り替えても同じアダプタを読めること、同じアダプタ ID が常に同じダイジェストを指すことを契約にします。

## 公開 API は配置先を見せない

クライアントが呼ぶ URL は、プロバイダーを切り替えても変えません。
`<deployment>.arkor.app/v1/chat/completions` のような安定した入口を維持し、Router が Ready な候補へ転送します。

推論ディスパッチは、候補の方言、LoRA 対応、機能上の不適合、ヘルス状態を見てフェイルオーバーします。
ただし、この要求単位の判定と、GPU の配置先を選ぶ判定は混ぜません。
配置が Ready でも、特定のリクエストが要求する構造化出力を処理できない場合は、そのリクエストだけ別候補へ送る必要があるためです。

ストリーミング開始後のフェイルオーバーには限界があります。
一部のトークンを利用者へ返した後で別レプリカへ再送すると、出力の重複や不整合が起きます。
Router が安全に再試行できるのは、応答ヘッダーまたは最初の SSE イベントを返す前までとし、それ以降の切断は観測可能な失敗として返します。

公開入口では Arkor のデプロイキーを検証し、各クラウドの vLLM は Arkor からの通信だけを受け付けます。
AWS と GCP ではワークロード ID を使い、静的な鍵が必要な Runpod では鍵を配置ごとに分けます。

モデルのライセンスとデータ所在地も配置条件です。
技術的に起動できても、組織ポリシーが許可しないリージョンは価格比較の前に候補から除外します。

## 自動配置と固定配置

配置先を常に自動選択すると、データ所在地、既存のクラウド契約、障害試験の再現性を守れない場合があります。
そのため、配置条件は `auto`、候補の限定、単一プロバイダーへの固定を区別します。

`auto` では GCP、AWS、Runpod の状態と配置スコアから実行先を選びます。
候補を限定する場合は、許可したプロバイダーとリージョンの中だけで同じ判定を行います。
固定配置では自動フェイルオーバーの範囲が狭くなるため、リージョン障害時の挙動も配置条件へ含めます。

削除操作も非同期です。
削除要求を受理した状態と、上流の GPU が実際に消えた状態を分けなければ、孤児リソースと課金を検出できません。

## Arkor が引き受ける責務

マルチクラウド推論基盤の目的は、各社の違いを一つの巨大な共通 API で覆い隠すことではありません。
GPU の在庫、課金方式、認証、永続ボリュームには実際の違いがあり、その差を消したふりをすると障害時の判断材料まで失われます。

Arkor が統一するのは、Serve 要求、公開 API の能力、配置の状態機械、ルーティング、利用量、回収確認です。
各プロバイダーの違いは接続部分と配置記録に残し、Arkor が明示的に比較します。

この境界によって、常時稼働に向く AWS、弾力的に配置できる GCP、短い手順で GPU Endpoint を作れる Runpod を、同じ推論基盤の異なる実行先として扱えます。
Modal を追加する場合も、公開 API を増やすのではなく、この境界へ新しい配置先を接続します。

Arkor のマルチクラウド推論基盤は、要求した推論契約を満たす配置を選び、その配置が壊れたときに別の配置へ収束し、不要になった GPU が消えたことまで確認する仕組みです。

## 参考資料

- [SkyServe: Serving AI models on any infra](https://docs.skypilot.ai/en/latest/serving/sky-serve.html)
- [SkyServe Spot Policy](https://docs.skypilot.ai/en/latest/serving/spot-policy.html)
- [Runpod Serverless Load Balancing](https://docs.runpod.io/serverless/load-balancing/overview)
- [Runpod Serverless endpoint configuration](https://docs.runpod.io/serverless/endpoints/endpoint-configurations)
- [Modal の vLLM 推論例](https://modal.com/docs/examples/vllm_inference)
- [Modal Web endpoints](https://modal.com/docs/guide/webhooks)
- [vLLM OpenAI-Compatible Server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/)
