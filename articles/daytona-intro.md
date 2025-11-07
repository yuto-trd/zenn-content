---
title: "Daytonaの紹介 - お手軽にサンドボックス環境を作れる！"
emoji: "☀️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Daytona", "Sandbox"]
published: false
publication_name: "romanark"
---

# はじめに

こんにちは！👋

最近、AIが生成したコードや信頼できないコードを安全に実行したいというニーズが高まっていますね。
例えば、Claude Code on the web、Codex Web、LovableやReplitなどのサービスをはじめとしたAI Agentサービスでサンドボックス環境が必要とされるケースが増えています。

そこで今回は、そんな課題を解決してくれる **Daytona** というサービスを紹介したいと思います！🎉

@[card](https://www.daytona.io/)

## Daytonaとは？

Daytonaは、AIが生成したコードや信頼できないコードを安全に実行するためのサンドボックス環境を提供してくれるサービスです。

とにかく使いやすさが特徴的で、一般的なパブリッククラウドサービスのような複雑な設定なしに、すぐにサンドボックス環境を立ち上げて使い始めることができます。

主な機能をざっと見てみましょう：
- TypeScriptとPythonのサポート
- Dockerイメージのカスタマイズ
- ファイルシステムの操作
  - 基本的な操作から、パーミッション設定、検索と置換まで一通り対応
- ネットワークアクセスの制御
  - 最大5つのCIDRブロックの許可が可能
  - ※インターネットへのアクセスは上位Tierが必要です
- 実行時間とリソースの制限
  - vCPU、メモリ、ストレージ、実行時間を細かく制限可能
  - デフォルトは1vCPU、1GBメモリ、3GiBストレージ、15分
- Git操作
  - Git操作のための専用のAPIが用意されています
  - Clone、Branch操作、Commit、Push、Pull、Status実行が可能
  - 認証はパスワード認証のみ対応なので、GitHubならPersonal Access Tokenを使いましょう
- 任意のコマンド・コードの実行
  - バックグラウンド実行も可能です
  - ドキュメントには載っていないのですが、sudoでのコマンド実行も可能でした
- 擬似ターミナル
  - 本物のターミナルのようにキーの入力を送信できます
- ログの取得
  - ストリーミングと一括取得の両方に対応しています
- SSHアクセス
  - アクセス用トークンを発行して、SSHクライアントからアクセス可能
  - `ssh <token>@ssh.app.daytona.io` という感じでアクセス
  - トークンの有効期限も設定できます
- プレビューリンクの発行
  - ポートを指定して、外部アクセス可能なプレビューリンクとトークンを発行
  - ブラウザアクセスは自動認証、curlなどではトークンを使用
- Computer Use
  - GUIアプリケーション用の仮想デスクトップ環境まで利用可能
  - マウス、キーボード、スクリーンショット操作に対応
  - DaytonaダッシュボードからVNCアクセスもできます

## 実際に触ってみよう

では、実際にDaytonaを使ってみましょう！今回はNode.jsのサンドボックスを作成して、Honoのプロジェクトを作成、ビルド、起動、そしてプレビューリンクでのアクセスまでを一通り体験してみます。

嬉しいことに、Daytonaはクレジットカードを登録するだけで**100ドル分のクレジット**がもらえます！😊

それでは、まずはアカウントを作成してクレジットカードを登録してみましょう。
https://www.daytona.io
![Daytonaのアカウント作成画面](/images/daytona-intro/signup.png)

![Daytonaのダッシュボード](/images/daytona-intro/before-receive-credit.png)

次に、APIキーを発行してみましょう！🔑 サイドバーの「Keys」を選択してから、「Create Key」をクリックします。
![DaytonaのAPIキー発行画面](/images/daytona-intro/api-keys.png)
![DaytonaのAPIキー発行ダイアログ](/images/daytona-intro/api-key-dialog.png)
![DaytonaのAPIキー発行完了](/images/daytona-intro/api-key-created.png)

さあ、いよいよコードを書きましょう！✨

まずは作業用のディレクトリを作成して、必要なパッケージをインストールします。

**package.json**
```json
{
  "type": "module",
  "dependencies": {
    "@daytonaio/sdk": "^0.108.0"
  },
  "devDependencies": {
    "@types/node": "^24.7.0"
  }
}
```

**インストールコマンド**
```bash
npm install
# パッケージマネージャーがpnpmやyarnの場合は、以下のコマンドを使ってください
# pnpm install
# yarn install
```

パッケージのインストールが完了したら、次に`index.ts`を作成しましょう。以下のコードをコピーして貼り付けてください！📝
```typescript
import { Daytona } from '@daytonaio/sdk';

// Daytona クライアントを初期化
const daytona = new Daytona({ apiKey: 'ここにAPIキーを入力' });

// サンドボックスのインスタンスを作成
const sandbox = await daytona.create({
    language: 'typescript',
});

// コマンドを実行
console.log("npm create を実行中...");
const response = await sandbox.process.executeCommand("npm create hono@latest ./my-app -- --template nodejs --install --pm npm");
console.log(response.result);

console.log("ビルドを実行中...");
const response2 = await sandbox.process.executeCommand("npm run build", "my-app");
console.log(response2.result);

// 対話型セッションを開始
const ptyHandle = await sandbox.process.createPty({
    id: 'interactive-session',
    cols: 300,
    rows: 100,
    cwd: 'my-app',
    onData: (data) => {
        const text = new TextDecoder().decode(data);
        process.stdout.write(text);
    },
});

await ptyHandle.waitForConnection();
await ptyHandle.sendInput('npm run start\n');

// プレビューリンクを発行
const previewInfo = await sandbox.getPreviewLink(3000);
console.log(`プレビューリンク: ${previewInfo.url}`);
console.log(`プレビュートークン: ${previewInfo.token}`);

// ユーザーからの入力を受け付ける
console.log("対話型セッションを開始しました。Ctrl+C exit で終了します。");
process.stdin.setRawMode?.(true);
process.stdin.resume();
process.stdin.on('data', async (data) => {
    await ptyHandle.sendInput(data);
});

// セッションの終了を待機
const result = await ptyHandle.wait();
process.stdin.setRawMode?.(false);
process.stdin.pause();

console.log(`セッションが終了しました。終了コード: ${result.exitCode}`);

// 後片付け
await sandbox.delete();
```

コードの準備ができたら、いよいよ実行してみましょう！🎉

```bash
npx tsx index.ts
```

実行すると、こんな感じのログが出力されます：
```
npm create を実行中...
npm warn exec The following package was not found and will be installed: create-hono@0.19.2

> npx
> "create-hono" ./my-app --template nodejs --install --pm npm

create-hono version 0.19.2
✔ Using target directory … ./my-app
- Cloning the template
✔ Cloning the template
- Installing project dependencies
✔ Installing project dependencies
🎉 Copied project files
Get started with: cd ./my-app
npm notice
npm notice New minor version of npm available! 11.4.2 -> 11.6.1
npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.6.1
npm notice To update run: npm install -g npm@11.6.1
npm notice

ビルドを実行中...

> build
> tsc


プレビューリンク: https://3000-{sandbox_id}.proxy.daytona.works
プレビュートークン: 🤫
対話型セッションを開始しました。Ctrl+C exit で終了します。
npm run start
%
sandbox_id% npm run start

> start
> node dist/index.js

Server is running on http://localhost:3000
```

この状態で、ブラウザからプレビューリンクにアクセスしてみると...

![Preview URLの警告画面](/images/daytona-intro/preview-url-warning.png)

最初にこんな警告画面が表示されます。「I Understand, Continue」をクリックすると、Honoの初期ページにアクセスできます。
![Honoの初期ページ](/images/daytona-intro/hono-initial-page.png)

## まとめ

いかがでしたでしょうか？Daytonaを実際に使ってみて、かなり機能が豊富で痒いところに手が届くサービスだと感じました！
今回はサンプルコードとしてコマンド実行とプレビューリンクの機能を使用してHonoのプロジェクトを作成しましたが、他の機能もぜひ試してみたいですね。
AIが生成したコードの実行環境や、信頼できないコードのテスト環境として、Daytonaは本当に頼りになるサービスだと思います。100ドルのクレジットもあるので、気軽に試してみる価値は十分あると思います！
