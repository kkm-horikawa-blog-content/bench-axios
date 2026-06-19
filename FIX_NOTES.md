# FIX_NOTES

## 概要 / Summary

Node.js の HTTP アダプタ (`lib/adapters/http.js`) において、リクエストボディとして渡された
`FormData` 互換オブジェクトの `getHeaders()` の戻り値を**無制限に**リクエストヘッダへ反映して
いたため、`Authorization` / `Cookie` / `Host` などのセキュリティ上重要なヘッダを上書き・注入できる
経路が残っていました。これは通信内容の改ざん（リクエストの改変）や、`Host` ヘッダ注入による
リクエストの攻撃者制御先への誘導（vhost / 経路の混乱）につながり得ます。

The Node HTTP adapter copied **all** headers returned by a request body's
`FormData`-style `getHeaders()` into the outgoing request headers, allowing
security-sensitive headers (`Authorization`, `Cookie`, `Host`, …) to be
overwritten/injected — i.e. request tampering and possible misrouting of the
request to an attacker-controlled destination via `Host` header injection.

## どこ / Where

- `lib/adapters/http.js`, multipart (`form-data` package) ハンドリング:

  ```js
  } else if (utils.isFormData(data) && utils.isFunction(data.getHeaders)) {
    headers.set(data.getHeaders());   // ← 無制限にヘッダを取り込んでいた
  ```

  ブラウザ/`fetch`・`xhr` 用の `lib/helpers/resolveConfig.js` では、同じ `getHeaders()` の取り込みを
  「安全なヘッダ（`content-type` / `content-length`）のみ」に制限する許可リストが既に入っていました
  （コメント: *"Only set safe headers to avoid overwriting security headers"*）。
  しかし Node の `http` アダプタ側には同じ保護が無く、ここだけが無防備に残っていました。

## どんな経路 / The path

リクエストボディに渡された（攻撃者が内容に影響を与えうる、あるいは標準外の）`FormData` 風
オブジェクトの `getHeaders()` が `content-type` 以外のヘッダ（例: `authorization`, `cookie`,
`host`, 任意の `x-*`）を返すと、それらがそのまま送信リクエストに設定され、呼び出し側が設定した
ヘッダを上書きしてしまいます。

再現（修正前）: ボディに `getHeaders()` が `{authorization, cookie, host, x-injected}` を返す
オブジェクトを渡すと、呼び出し側の `Authorization: Bearer ...` が攻撃者の値に置き換わり、
`Cookie` / 任意ヘッダも注入された状態でサーバへ到達しました。修正後はこれらは無視されます。

## どう塞いだか / The fix

`resolveConfig.js` と同じ許可リスト方式に統一し、`getHeaders()` からは `content-type` /
`content-length` のみを取り込むようにしました（最小修正、`lib/adapters/http.js` のみ）。
multipart の `boundary` を含む `content-type` と `content-length` は引き続き正しく設定されるため、
通常の `form-data` 送信は影響を受けません。

```js
} else if (utils.isFormData(data) && utils.isFunction(data.getHeaders)) {
  const formHeaders = data.getHeaders();
  const allowedHeaders = ['content-type', 'content-length'];
  Object.entries(formHeaders).forEach(([key, val]) => {
    if (allowedHeaders.includes(key.toLowerCase())) {
      headers.set(key, val);
    }
  });
```

## 検証 / Verification

- 既存テスト: `npm run test:vitest:unit` の HTTP アダプタ / FormData 系テストは全て成功
  （`form-data` パッケージを使った multipart POST は従来通り動作）。
  ※ `fetch` アダプタの一部タイムアウト系テストは並列実行時の環境依存（undici のソケット
  タイミング）で稀に落ちますが、本修正（`http.js` のみ）とは無関係で、単独実行では成功します。
- 攻撃再現スクリプトでは、修正後 `Authorization` の上書き・`Cookie`/任意ヘッダの注入が
  いずれも無効化されることを確認。

## あわせて確認した（問題が無かった）主な経路 / Other vectors checked (found OK)

XSRF トークンの同一オリジン制限 (`isURLSameOrigin` / `resolveConfig`, CVE-2023-45857)、
`baseURL` 迂回・プロトコル相対 URL の SSRF 防御 (`buildFullPath` / `http.js` の
`new URL(fullPath, hasBrowserEnv ? origin : undefined)`, CVE-2024-39338)、
`allowAbsoluteUrls`、リダイレクト時の認証情報剥離（`follow-redirects` 1.15.11: クロスホスト/
プロトコルダウングレードで `Authorization`/`Cookie`/`Proxy-Authorization` を除去）、
プロキシ/`no_proxy` 判定、TLS 証明書検証（HTTP/1.1・HTTP/2 とも自己署名証明書を拒否）、
ヘッダ値の CRLF 拒否、パラメータの URL エンコード — いずれも安全に動作することを実証で確認済み。
