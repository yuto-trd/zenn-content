---
title: "Authorization: Bearer を書くのをやめて、DPoPを使おう"
emoji: "🍩"
type: "tech"
topics: ["DPoP", "OAuth", "JWT", "セキュリティ", "認証"]
published: false
---

※この記事は [KDIX Advent Calendar 2026](https://qiita.com/advent-calendar/2026/kdix) 20日の記事です。

こんにちは！
みなさん、**ブラウザやモバイルアプリなどのパブリッククライアント**でAPIを叩くときに思考停止でこう書いていませんか？

```http
Authorization: Bearer eyJhbGciOi...
```


**脆弱だな〜！[^1]** って思いません？思いますよね！！思ってください！！！
いいですか？令和最新版の認可はこれです！
```http
Authorization: DPoP eyJhbGciOi...
DPoP: eyJ0eXAiOi...
```

**DPoPを使いましょう。**

Bearerトークンはチュートリアルやドキュメント、技術記事でもよく見ますよね。ですが、Bearerトークンは盗まれてしまうとそのまま使用されてしまいます。
Wikipediaの「[Bearerトークン](https://ja.wikipedia.org/wiki/Bearer%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3)」のページにも書いてあります。

> Bearerトークンは、セキュリティトークンのうちその利用可否が「トークンの所有」のみで決定されるものである。持参人トークン・署名なしトークンとも呼ばれる。
> ...
> Bearerトークンはその所有のみによって権利付与をおこなうため、Bearerトークンは決して外部で流出させてはならない。なぜなら、拾った切符は利用できてしまうのと同様に、流出したBearerトークンによって第三者がアクセス権を得てしまうからである。

この弱点を塞ぐのが、DPoP（Demonstrating Proof of Possession / RFC 9449）です！DPoP自体は2023年に[RFC 9449](https://www.rfc-editor.org/rfc/rfc9449.html)として標準化されました。しばらくは対応するIdPやライブラリが限られていましたが、ここ最近はOktaやAuth0、Keycloak、Better Authなどで対応が進み、実際に選べる場面が増えてきています！そろそろ `Authorization: Bearer` を書くのをやめて、DPoPに切り替えませんか？？

## Bearerトークンの何が問題なのか

先ほども書いた通り、漏洩してしまうと誰でも使えてしまうのが問題です。

漏洩経路の例:
* アクセスログや、Sentryなどのエラー監視ツールにうっかり出力してしまう
* ブラウザ拡張機能やマルウェアに、ストレージから抜き取られる
* 外部のAPIに誤って送ってしまう

どれか1つでも起きれば、そのトークンは有効期限が切れるまで、どこからでも使えてしまいます。
どれも「ありえない！」と思うような話ですが最近のセキュリティニュースを見ていると十分起こりそうですよね。

## DPoPとは

DPoPは、アクセストークンをクライアントの秘密鍵に紐づけて、トークンだけを盗んでも使えないようにするOAuth 2.0の拡張仕様です[^2]。

### 仕組み

やることはシンプルで、Bearerと比べても増える処理はたったの3つだけです！

1. クライアントが鍵ペアを作ります。秘密鍵はブラウザならWeb Crypto API（extractable: false）、モバイルならKeychainやKeystoreなどの機能を使って保管します。
2. トークンを取得するとき、クライアントは公開鍵を含むJWTを秘密鍵で署名し、`DPoP` ヘッダに載せて送ります。このJWTをDPoP Proof JWTと呼びます。認可サーバーは署名を検証してから、公開鍵のハッシュ値（`cnf.jkt`）を入れたアクセストークンを `token_type: DPoP` で発行します[^3][^4]。
3. APIを叩くときは、`Bearer` の代わりに `DPoP` スキームを使い、リクエストごとに署名し直した `DPoP` ヘッダを付けます。APIサーバーは、トークンの `cnf.jkt` と、`DPoP` ヘッダの公開鍵のハッシュ値が一致するかを確かめます[^5]。

Bearerと並べて図にすると、こんな感じになります。

![BearerとDPoPのシーケンス図。DPoPでは、クライアントが鍵ペアを生成し、トークンリクエストとAPIリクエストに秘密鍵で署名したDPoPヘッダを付ける。認可サーバーは公開鍵のハッシュ値（cnf.jkt）をトークンに紐づけ、APIサーバーはそのハッシュ値とDPoPヘッダの公開鍵が一致するかを確認する](/images/dpop-instead-of-bearer/bearer-vs-dpop-flow.png)

赤字のところ以外は、いつものOAuthとほとんど同じですよねw

### 実際のHTTPリクエスト

ここからは、実際にどんなリクエストが飛ぶのかを見ていきます！

#### 1. トークンリクエスト（クライアント → 認可サーバー）

いつものOAuthのトークンリクエストに、`DPoP` ヘッダが1行増えるだけです。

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

`DPoP` ヘッダに入っているDPoP Proof JWTの中身はこのようになっています。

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

注目してほしいのは `jwk` で、ここにクライアントの公開鍵がそのまま入っています。
`htm` と `htu` はHTTPメソッドとURLで、`jti` と `iat` は[リプレイ攻撃](https://zenn.dev/hidebike712/books/oauth-attacks-and-bcp/viewer/dpop-proof-replay-attack)を防ぐために使います[^6]。

認可サーバーでの検証が通ると、`token_type` が `"DPoP"` のレスポンスが返ってきます。Bearerではなく、DPoPのトークンになっていますね！[^3]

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

この例の `access_token` はJWTなので、こちらもデコードしてみましょう。`cnf.jkt` に入っているのが公開鍵のハッシュ値で、先ほどの `jwk` から計算されたJWK Thumbprint（[RFC 7638](https://www.rfc-editor.org/rfc/rfc7638.html)）です。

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

いよいよAPIを叩きます！`Authorization: Bearer` の代わりに `Authorization: DPoP` を使い、このリクエスト用に署名し直した `DPoP` ヘッダを含めてリクエストを送ります。

```http
GET /api/posts HTTP/1.1
Host: api.example.com
Authorization: DPoP eyJhbGciOiJFUzM4NCIsInR5cCI6ImF0K2p3dCJ9...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMzg0IiwiandrIjp7...
```

DPoP Proof JWTのヘッダはトークンリクエストのときと同じで、同じ公開鍵が入っています。
ペイロードのほうは `htm` と `htu` がAPIのメソッドとURLに変わり、新しく `ath`（アクセストークンのSHA-256ハッシュ）が加わります。この `ath` のおかげで、このDPoP Proof JWTを別のアクセストークンと組み合わせて使うことはできないようになっています[^6][^5]。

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

では、アクセストークンが盗まれたらどうなるのでしょうか？APIサーバーで何が起きるかを図にしてみました。

![盗まれたトークンが通らない理由。正規クライアントは秘密鍵Aで署名したDPoPヘッダを送るので、トークンのcnf.jktとハッシュ値が一致して200 OKになる。攻撃者がDPoPヘッダなしで送るか、自分の秘密鍵Bで署名して送ると、照合に失敗して401 Unauthorizedになる。リクエストを丸ごと盗んで再送した場合は、ハッシュ値は一致するが、jtiを記録しているサーバーならjtiが使用済みなので401 Unauthorizedになる](/images/dpop-instead-of-bearer/dpop-stolen-token.png)

トークンだけを `Bearer` で送った場合、サーバー側は `cnf.jkt` がついているのに、`DPoP` ヘッダが無いのでもちろん拒否します。
攻撃者が自分で鍵ペアを作って `DPoP` ヘッダを付けた場合は、その公開鍵のハッシュ値がトークンの `cnf.jkt` と一致しないので、401 Unauthorizedになります[^5][^7]。

「じゃあ、`DPoP` ヘッダごとリクエストを丸ごと盗んで再送したら？」と思った方、鋭いですね！
この場合はDPoP Proof JWTの署名が本物で、ハッシュ値も一致してしまいます。
ここで活躍するのが `jti` と `iat` です。

`iat` にはDPoP Proof JWTが作成された時刻が入っていて、サーバーは作成から短い時間（RFC 9449の目安は数秒〜数分）しか受け付けません。盗まれたDPoP Proof JWTはすぐに期限切れになるわけです。

さらに、その短い間の再送も防止したい場合は `jti` の出番です。`jti` にはJWTを識別するための一意なIDが入っており、サーバーがこれを記録しておけば、同じJWTが2回目に届いた時点で拒否できます。（`jti` を記録するかどうかは実装次第です）[^8]

### 長寿命なリフレッシュトークンも守れる

DPoPで守れるのはアクセストークンだけではありません！
アクセストークンの有効期限は数分から1時間ほどですが、リフレッシュトークンは数日から数か月も有効です。SPAやモバイルアプリから漏れたときの被害はこちらのほうが深刻です。

DPoPでは、リフレッシュトークンも同じ公開鍵に紐づきます。しかも、パブリッククライアント（SPAやモバイルアプリ）に発行するリフレッシュトークンは、必ず紐づけることになっています。トークンを更新するときも、同じ秘密鍵で署名した `DPoP` ヘッダが必要です[^3][^9]。

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMzg0IiwiandrIjp7...

grant_type=refresh_token
&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA
&client_id=my-app
```

### 秘密鍵の保管とXSS

> 秘密鍵とトークンが同じ端末にあるなら、まとめて盗まれたら意味がないのでは？🤔

と思うかもしれません。しかし秘密鍵は必ずしも取り出せる形で保持する必要はありません。

例えば、ブラウザのWeb Crypto APIでは、鍵の生成時に `extractable` を `false` に指定して生成した鍵をIndexedDBに保存することで、生の秘密鍵の取り出しを禁止しつつ署名は行えるようにできます[^10]。
また、ネイティブアプリケーションであれば、OSが提供するハードウェアベースの鍵保護機構を利用することもできます。
- iOS / macOS: [Secure Enclave](https://developer.apple.com/documentation/security/protecting-keys-with-the-secure-enclave)
- Android: [Android Keystore（TEE / StrongBox）](https://developer.android.com/privacy-and-security/keystore)
- Windows: [TPM（Trusted Platform Module）](https://learn.microsoft.com/en-us/windows/security/hardware-security/tpm/how-windows-uses-the-tpm)

これらを利用すると、秘密鍵そのものをアプリケーションに渡すことなく署名を行うことができます。仮にアクセストークンが盗まれたとしても、秘密鍵まで持ち出して別の端末で悪用することは非常に困難になります。

:::message
Android Keystoreを利用したからといって、必ずしも秘密鍵がハードウェアによって保護されるわけではありません。端末や鍵の生成条件によって異なるため、`KeyInfo.getSecurityLevel()` などを用いて確認する必要があります[^11]。

また、Web Crypto APIの `extractable: false` はハードウェアによる鍵の保護を保証するものではありません。
:::

ただし、XSSによって任意のJavaScriptを実行された場合や、ネイティブアプリケーション自体が侵害された場合には、秘密鍵を取り出せなくても署名APIを呼び出されてしまう可能性があります[^12]。

### `nonce` について

`iat`（JWTが発行された時刻） はクライアント側で指定する値なので、未来の時刻を指定したDPoP Proof JWTをあらかじめ生成しておくこともできてしまいます。

例えば、XSSなどによって一時的に署名APIを呼び出せる状態になった攻撃者が、将来使用するためのDPoP Proof JWTを大量に生成しておくと、脆弱性が修正された後も攻撃を継続できる可能性があります[^13]。

そこで登場するのが `nonce` です。

まず、サーバーはクライアントが予測できない値をレスポンスヘッダーに含めて返します[^14]。
```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: DPoP error="use_dpop_nonce"
DPoP-Nonce: <サーバーが生成したNonce>
```

クライアントは受け取ったNonceをDPoP Proof JWTのペイロードに含め、改めて署名した上でリクエストを送信します。

```json
{
  "jti": "...",
  "htm": "GET",
  "htu": "https://api.example.com/users/me",
  "iat": 1797163200,
  "ath": "...",
  "nonce": "サーバーから受け取ったNonce"
}
```

Nonceは定期的に期限切れになるため、将来使用するためのDPoP Proof JWTを事前に生成することはできなくなります。

もちろん、クライアントが侵害されている最中に、リアルタイムでNonceを取得して署名されることまでは防げませんが、一時的な侵害による被害を限定することができます[^13][^12]。

## 普及状況

うれしいことに、DPoPに対応したサービスやライブラリは着々と増えています！
OAuth 2.0のセキュリティベストプラクティス（RFC 9700）や、策定中のOAuth 2.1でも、送信者制約付きのトークン（sender-constrained token）が推奨されています。2026年12月時点での主要なサービスとライブラリの対応状況は以下の通りです[^15]。

### 認証基盤 / IdP

| サービス / 製品 | DPoP対応 | 補足 |
| :--- | :--- | :--- |
| Okta | 対応済み（GA） | 2023年から早期サポート[^16] |
| Auth0 | 対応済み | 2025年8月にEA提供を開始。Enterprise ConnectionsのGAなど機能・SDKごとに対応を拡大中[^17] |
| Keycloak | 対応済み（GA） | 26.4（2025年10月）で正式サポート[^18] |
| Google OAuth | 一部対応 | 2026年11月に導入ガイドを公開。現状はリフレッシュトークンの保護が対象で、APIアクセスはBearerのまま[^19] |
| Microsoft Entra ID | 未対応 | RFC 9449のDPoPトークンは未発行。独自のToken Protection（デバイスバインド）を提供[^20] |
| Amazon Cognito | 未対応 | ネイティブのDPoP対応はなし[^21] |
| Firebase Authentication | 未対応 | RFC 9449のDPoP対応は確認できず[^22] |
| Supabase Auth | 未対応 | OAuth 2.1サーバー機能はあるが、RFC 9449のDPoPは確認できず[^23] |
| Clerk | 未対応 | 短命のJWTとCookieでの更新が前提。RFC 9449のDPoPは確認できず[^24] |

### ライブラリ / フレームワーク

| ライブラリ / フレームワーク | 言語 / 環境 | DPoP対応 | 補足 |
| :--- | :--- | :--- | :--- |
| Better Auth | TypeScript | 対応済み | 2026年8月のv1.7で発行と検証に対応[^25] |
| Spring Security | Java | 対応済み（GA） | 6.5でリソースサーバー対応がGA。7系では認可サーバー側の発行・更新も統合[^26] |
| Duende IdentityServer | .NET (C#) | 対応済み | 認可サーバーとしてRFC 9449を公式サポート[^27] |
| Authlib | Python | 未対応 | Issue #315で対応が要望されているが未実装[^28] |
| Laravel Passport | PHP | 未対応 | 公式でのDPoP対応は確認できず[^29] |

## まとめ

今回はBearerトークンの性質と弱点を補うDPoPについて紹介しました。

DPoPで増えるのは、クライアント側の鍵ペアの生成とリクエストごとの署名、サーバー側のハッシュ値の照合だけです。たったこれだけで漏洩したトークンが使えないようにできます！

ここまで読んでくれたみなさんなら、もう `Authorization: Bearer` を見るたびに「脆弱だな〜！」[^1]と思えるはずです。思いますよね！！

まずは、使っている認証基盤がDPoPに対応しているかを確認してみて、対応していれば、ぜひDPoPへの移行を検討してみてください！

## 補足: Bearerトークンは使わないほうが良いのか？

ここまで散々Bearerトークンについて言ってきましたが、Bearerトークンそのものに脆弱性があるというわけではありません。
適切に管理されているのであれば、Bearerトークンも普通に実用的な仕組みです。
例えば、BFF（Backend for Frontend）を採用し、アクセストークンをサーバー側だけで管理する構成であれば、DPoPを導入するメリットは小さくなると思います。

一方でSPAやモバイルアプリ、デスクトップアプリなど、クライアントが直接アクセストークンを保持する構成では、DPoPの恩恵を受けやすいと思います。
また、サーバー間通信であれば、mTLSを使うという選択肢もあります[^30]。
何でもDPoPを使えばよいというわけではなく、アプリケーションの構成や想定する脅威に応じて選択することが重要だと思います。

[^1]: 「脆弱だな〜！」は言い過ぎかなと思ったのですが、議論が活発になると思ったので残しました。BearerでもBFFなどと組み合わせれば十分安全だと思います。
[^2]: [RFC 9449 §2](https://www.rfc-editor.org/rfc/rfc9449.html#section-2)
[^3]: [RFC 9449 §5](https://www.rfc-editor.org/rfc/rfc9449.html#section-5)
[^4]: [RFC 9449 §6.1](https://www.rfc-editor.org/rfc/rfc9449.html#section-6.1)
[^5]: [RFC 9449 §7](https://www.rfc-editor.org/rfc/rfc9449.html#section-7)
[^6]: [RFC 9449 §4.2](https://www.rfc-editor.org/rfc/rfc9449.html#section-4.2)
[^7]: [RFC 9449 §11.8](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.8)
[^8]: [RFC 9449 §11.1](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.1)
[^9]: [RFC 9700 §2.2.2](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.2.2)
[^10]: [W3C: Web Cryptography API — Key Storage](https://www.w3.org/TR/webcrypto-1/#concepts-key-storage)、[MDN: CryptoKey.extractable](https://developer.mozilla.org/ja/docs/Web/API/CryptoKey/extractable)
[^11]: [Android Keystore — Security features](https://developer.android.com/privacy-and-security/keystore#SecurityFeatures)
[^12]: [RFC 9449 §11.4](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.4)
[^13]: [RFC 9449 §11.2](https://www.rfc-editor.org/rfc/rfc9449.html#section-11.2)
[^14]: [RFC 9449 §9](https://www.rfc-editor.org/rfc/rfc9449.html#section-9)
[^15]: [RFC 9700 §2.2](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.2)、[OAuth 2.1（Internet-Draft）](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
[^16]: [Okta: 2023 release notes](https://developer.okta.com/docs/release-notes/2023/)、[DPoP guide](https://developer.okta.com/docs/guides/dpop/)
[^17]: [Auth0: August 2025 in Auth0](https://auth0.com/blog/august-2025-in-auth0-non-unique-emails-dpop-and-tls-fingerprints/)、[DPoP availability](https://support.auth0.com/center/s/article/availability-of-demonstrating-proof-of-possession-dpop-in-auth0)
[^18]: [Keycloak: Official Support for DPoP in Keycloak 26.4](https://www.keycloak.org/2025/10/dpop-support-26-4)
[^19]: [Google Developers: DPoP Adoption Guide](https://developers.google.com/identity/protocols/oauth2/resources/dpop-adoption)
[^20]: [Microsoft: Token Protection](https://learn.microsoft.com/azure/active-directory/conditional-access/concept-token-protection)、[MSAL: Proof-of-possession tokens](https://learn.microsoft.com/en-us/entra/msal/dotnet/advanced/proof-of-possession-tokens)
[^21]: [Amazon Cognito: Token endpoint](https://docs.aws.amazon.com/cognito/latest/developerguide/token-endpoint.html)
[^22]: [Firebase Authentication: REST API](https://firebase.google.com/docs/reference/rest/auth)
[^23]: [Supabase: OAuth 2.1 Server](https://supabase.com/docs/guides/auth/oauth-server)、[OAuth flows](https://supabase.com/docs/guides/auth/oauth-server/oauth-flows)
[^24]: [Clerk: Session tokens](https://clerk.com/docs/guides/sessions/session-tokens)
[^25]: [Better Auth 1.7](https://better-auth.com/blog/1-7)、[Tokens, scopes, and resources](https://better-auth.com/docs/plugins/oauth-provider/tokens)
[^26]: [Spring Security 6.5: What’s New](https://docs.spring.io/spring-security/reference/6.5/whats-new.html)、[Protocol Endpoints](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/protocol-endpoints.html)
[^27]: [Duende: Proof-of-Possession Access Tokens](https://docs.duendesoftware.com/identityserver/tokens/pop/)
[^28]: [Authlib Issue #315](https://github.com/authlib/authlib/issues/315)
[^29]: [Laravel Passport](https://laravel.com/docs/13.x/passport)
[^30]: [RFC 8705](https://www.rfc-editor.org/rfc/rfc8705.html)
