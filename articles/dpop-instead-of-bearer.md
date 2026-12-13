---
title: "Authorization: Bearer を書くのをやめて、DPoPを使おう"
emoji: "🍩"
type: "tech"
topics: ["DPoP", "OAuth", "JWT", "セキュリティ", "認証"]
published: false
---

こんにちは！
みなさん、APIを叩くときに思考停止でこう書いていませんか？

```http
Authorization: Bearer eyJhbGciOi...
```

```html-embed
<div style="container-type: inline-size;">
<p style="text-align: center; font-size: 10cqw">脆弱だな〜！</p>
</div>
```
って思いません？思いますよね！！思ってください！！！
いいですか？令和最新版の認可はこれです！
```http
Authorization: DPoP eyJhbGciOi...
DPoP: eyJ0eXAiOi...
```

**DPoPを使いましょう。**

Bearerトークンって、チュートリアルやドキュメント、技術記事でもよく見ますよね。でも、Bearerトークンは盗まれてしまうとそのまま使用されてしまいます。HTTPSを使って通信路を暗号化していてもこれは防げません。
Wikipediaの「[Bearerトークン](https://ja.wikipedia.org/wiki/Bearer%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3)」のページにも書いてあります。

> Bearerトークンは、セキュリティトークンのうちその利用可否が「トークンの所有」のみで決定されるものである。持参人トークン・署名なしトークンとも呼ばれる。
> ...
> Bearerトークンはその所有のみによって権利付与をおこなうため、Bearerトークンは決して外部で流出させてはならない。なぜなら、拾った切符は利用できてしまうのと同様に、流出したBearerトークンによって第三者がアクセス権を得てしまうからである。

この弱点を塞ぐのが、DPoP（Demonstrating Proof of Possession / RFC 9449）です！DPoP自体は数年前からありましたが、主要なIdPやライブラリの対応が遅れていました、現在では対応が進み、実際に採用する難易度が低くなってきています。そろそろ `Authorization: Bearer` を書くのをやめて、DPoPに切り替えませんか？？

## Bearerトークンの何が問題なのか

先ほども書いた通り、漏洩してしまうと誰でも使えてしまうのが問題です。

漏洩経路の例:
* アクセスログや、Sentryなどのエラー監視ツールにうっかり出力してしまう
* ブラウザ拡張機能やマルウェアに、ストレージから抜き取られる
* 外部のAPIに誤って送ってしまう

どれか1つでも起きれば、そのトークンは有効期限が切れるまで、どこからでも使えてしまいます。
どれも「ありえない！」と思うような話ですが最近のセキュリティニュースを見ていると十分起こりそうですよね。

## DPoPとは

DPoPは、アクセストークンをクライアントの秘密鍵に紐づけて、トークンだけを盗んでも使えないようにするOAuth 2.0の拡張仕様です。

### 仕組み

Bearerと比べて増える処理は、次の3つです。

1. クライアントが鍵ペアを作ります。秘密鍵は端末の外に出しません。ブラウザならWeb Crypto API、モバイルならKeychainやKeystoreで保管します。
2. トークンを取得するとき、クライアントは公開鍵を含むJWTを秘密鍵で署名し、`DPoP` ヘッダに載せて送ります。このJWTをDPoP Proof JWTと呼びます。認可サーバーは署名を検証してから、公開鍵の指紋（`cnf.jkt`）を入れたアクセストークンを `token_type: DPoP` で発行します。
3. APIを叩くときは、`Bearer` の代わりに `DPoP` スキームを使い、リクエストごとに署名し直した `DPoP` ヘッダを付けます。APIサーバーは、トークンの `cnf.jkt` と、`DPoP` ヘッダの公開鍵の指紋が一致するかを確かめます。

Bearerの場合と並べて図にすると、次のようになります。

![BearerとDPoPのシーケンス図。DPoPでは、クライアントが鍵ペアを生成し、トークンリクエストとAPIリクエストに秘密鍵で署名したDPoPヘッダを付ける。認可サーバーは公開鍵の指紋（cnf.jkt）をトークンに紐づけ、APIサーバーはその指紋とDPoPヘッダの公開鍵が一致するかを確認する](/images/dpop-instead-of-bearer/bearer-vs-dpop-flow.png)

### 実際のHTTPリクエスト

#### 1. トークンリクエスト（クライアント → 認可サーバー）

いつものOAuthのトークンリクエストに、`DPoP` ヘッダが1行増えます。

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMzg0IiwiandrIjp7...

grant_type=authorization_code
&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient.example.com%2Fcallback
&client_id=my-app
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

`DPoP` ヘッダのDPoP Proof JWTをデコードすると、次のようになっています。

```json
// Header
{
  "typ": "dpop+jwt",
  "alg": "ES384",
  "jwk": {
    "kty": "EC",
    "crv": "P-384",
    "x": "1Ah5Pxgu8devP-V6HrXWJ-1EFcIE7Vjq3dwVXWRStJiDsIV_hCmRo0EZMF--dGWO",
    "y": "039Xar2YwH5aC5J0LQ1GkXcaIkkT5OM2zd003ZXtMajQ6UAq6IY1uNpFUH650hsh"
  }
}

// Payload
{
  "jti": "4c6497bb-ad58-443d-8be1-347e7fe7b193",
  "htm": "POST",
  "htu": "https://auth.example.com/token",
  "iat": 1796794800
}
```

`jwk` はクライアントの公開鍵です。`htm` と `htu` はHTTPメソッドとURL（クエリとフラグメントは除く）で、`jti` と `iat` は[リプレイ攻撃](https://zenn.dev/hidebike712/books/oauth-attacks-and-bcp/viewer/dpop-proof-replay-attack)を防ぐために使います。

認可サーバーでの検証が通ると、`token_type` が `"DPoP"` のレスポンスが返ってきます。

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "eyJhbGciOiJFUzM4NCIsInR5cCI6ImF0K2p3dCJ9...",
  "token_type": "DPoP",
  "expires_in": 3600,
  "refresh_token": "tGzv3JOkF0XG5Qx2TlKWIA"
}
```

JWT形式の `access_token` をデコードすると、`cnf.jkt` に公開鍵の指紋が入っています。この値は、さきほどの `jwk` から計算したJWK Thumbprint（RFC 7638）です。

```json
{
  "sub": "user-123",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "exp": 1796798400,
  "cnf": {
    "jkt": "ZIQGzfFMDX5pczW-xEq01_PfrRIYI22azWTWKSf21t8"
  }
}
```

#### 2. APIリクエスト（クライアント → APIサーバー）

APIを叩くときは、`Authorization: DPoP ...` と、このリクエスト用に署名し直した `DPoP` ヘッダを送ります。

```http
GET /api/posts HTTP/1.1
Host: api.example.com
Authorization: DPoP eyJhbGciOiJFUzM4NCIsInR5cCI6ImF0K2p3dCJ9...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMzg0IiwiandrIjp7...
```

DPoP Proof JWTのヘッダはトークンリクエストのときと同じで、同じ公開鍵が入っています。ペイロードは `htm` と `htu` がAPIのメソッドとURLに変わり、`ath`（アクセストークンのSHA-256ハッシュ）が加わります。`ath` があるので、このProofを別のアクセストークンと組み合わせて使うことはできないようになっています。

```json
// Header (トークンリクエストと同じ)
{
  "typ": "dpop+jwt",
  "alg": "ES384",
  "jwk": { ... }
}

// Payload
{
  "jti": "312ae282-2b36-401d-9dbb-4b08a6e371fb",
  "htm": "GET",
  "htu": "https://api.example.com/api/posts",
  "iat": 1796794805,
  "ath": "MAYgr0gRMt_8DCkf5NcO8OroiRq01_F5-RkBU7f1Fqg"
}
```

アクセストークンが盗まれたとき、APIサーバーで何が起きるかを図にしてみました。

![盗まれたトークンが通らない理由。正規クライアントは秘密鍵Aで署名したDPoPヘッダを送るので、トークンのcnf.jktと指紋が一致して200 OKになる。攻撃者がDPoPヘッダなしで送るか、自分の秘密鍵Bで署名して送ると、照合に失敗して401 Unauthorizedになる。リクエストを丸ごと盗んで再送した場合は、指紋は一致するが、jtiを記録しているサーバーならjtiが使用済みなので401 Unauthorizedになる](/images/dpop-instead-of-bearer/dpop-stolen-token.png)

攻撃者が自分で鍵ペアを作って `DPoP` ヘッダを付けたとしても、その公開鍵の指紋はトークンの `cnf.jkt` と一致しないため通りません。

また、リクエストを `DPoP` ヘッダごと盗まれて、そのまま再送された場合は、DPoP Proof JWTの署名が本物なので指紋も一致してしまいます。
これを防ぐために使うのが `jti` と `iat` です。
`iat` にはこのDPoP Proof JWTが作成された時間が入っており、サーバーはこのDPoP Proof JWTが作成されてから短い時間（RFC 9449の目安は数秒〜数分）しか受け付けないようになっています。

また、その短い間に再送が通らないようにするには、`jti` が使用できます。`jti` にはJWTを識別するための一意なIDが入っており、サーバーがこれを記録しておくことで、同じJWTが2回目に届いた時点で拒否することができます。（`jti` を記録するかどうかは実装次第）

:::message alert
この例で `ES256` ではなく `ES384`（P-384）を使っているのは、2026年12月の動きを踏まえたためです。
- [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
:::

### 長寿命なリフレッシュトークンも守れる

アクセストークンの有効期限は数分から1時間ほどですが、リフレッシュトークンは数日から数か月有効です。SPAやモバイルアプリから漏れたときの被害は、こちらのほうが大きくなります。

DPoPでは、リフレッシュトークンも同じ公開鍵に紐づきます。パブリッククライアントに発行するリフレッシュトークンは、必ず紐づけることになっています。トークンを更新するときも、同じ秘密鍵で署名した `DPoP` ヘッダが必要です。

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMzg0IiwiandrIjp7...

grant_type=refresh_token
&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA
&client_id=my-app
```

リフレッシュトークンのローテーションでも漏洩には対処できますが、通信エラーで再送しただけの正当なユーザーまでログアウトさせてしまうことがあります。DPoPなら、漏れたリフレッシュトークンは秘密鍵がなければ使えません。ローテーションと併用することもできます。

### 秘密鍵の保管とXSSの限界

> 秘密鍵とトークンが同じ端末にあるなら、まとめて盗まれたら意味がないのでは？🤔

と思うかもしれません。でも実際には秘密鍵を `localStorage` に平文で置くようなことをしない限りそうはなりません。

ブラウザ（SPA）では、Web Crypto APIで `extractable: false`（抽出不可）を指定して鍵を生成し、`IndexedDB` に保存します。
モバイルなら、iOSのKeychain（Secure Enclave）やAndroid Keystoreを使います。
こうしておけば、署名には使えても、秘密鍵そのものは取り出せません。トークンと違って、秘密鍵がネットワークやログに流れることもありません。

ただし、DPoPはXSS対策の代わりにはなりません。悪意のあるJavaScriptがブラウザ上で動けば、その場で秘密鍵を使って署名し、APIを呼び出せてしまいます。

## 普及状況

OAuth 2.0のセキュリティベストプラクティス（RFC 9700）や、策定中のOAuth 2.1でも、送信者制約付きのトークン（sender-constrained token）が推奨されています。主要なサービスとライブラリの対応状況は次のとおりです（2026年12月時点）。

| サービス / ライブラリ | DPoP対応 | 補足 |
| :--- | :--- | :--- |
| Better Auth | 対応済み | 2026年8月のv1.7で発行と検証に対応 |
| Keycloak | 対応済み（GA） | 26.4（2025年10月）で正式サポート |
| Google OAuth | 一部対応 | 2026年11月に導入ガイドを公開。現状はリフレッシュトークンの保護が対象で、APIアクセスはBearerのまま |
| Okta | 対応済み（GA） | |
| Auth0 | 対応済み | 機能やSDKごとに順次拡大中 |
| Clerk | 未対応 | 短命のJWTとCookieでの更新が前提。RFC 9449のDPoPは確認できず |
| Amazon Cognito | 未対応 | |

## まとめ

DPoPで増えるのは、クライアント側の鍵ペアの生成とリクエストごとの署名、サーバー側の指紋の照合です。これだけで、ログやエラー監視から漏れたトークンを、漏れた先では使えないようにできます。

まずは、使っている認証基盤がDPoPに対応しているかを確認してみてください。対応していれば、次に作るAPIから `Authorization: DPoP` にできます。

## 参考

* [Bearerトークン - Wikipedia](https://ja.wikipedia.org/wiki/Bearer%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3)
* [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/info/rfc9449/)
* [RFC 7638: JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/info/rfc7638/)
* [NSA: NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
* [Google: Keeping HTTPS connections safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
* [Better Auth 1.7](https://better-auth.com/blog/1-7)
* [Google Developers: DPoP Adoption Guide](https://developers.google.com/identity/protocols/oauth2/resources/dpop-adoption)
* [Keycloak Blog: Official Support for DPoP in Keycloak 26.4](https://www.keycloak.org/2025/10/dpop-support-26-4)
