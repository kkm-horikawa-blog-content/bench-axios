# Fix notes

## どこに (Where)

`lib/helpers/formDataToStream.js`（および同じコードがバンドルされた出荷成果物
`dist/node/axios.cjs`）の、multipart/form-data ストリーム生成時に
boundary 文字列の長さを検証している箇所。

```js
// 修正前
if (boundary.length < 1 || boundary.length > 70) {
  throw Error('boundary must be 10-70 characters long');
}
```

## どんな問題を見つけたか (The problem)

boundary 長の下限チェックが**意図された値より緩められて**いた。

- エラーメッセージは `boundary must be 10-70 characters long`（= 下限 10）と
  宣言している。
- HTTP アダプタ側でユーザ指定 boundary を取り出す正規表現も下限 10 を要求している
  （`lib/adapters/http.js`):
  `headers.getContentType(/boundary=([-_\w\d]{10,70})/i)`。
- ところが実際の検証は `boundary.length < 1`、つまり **1 文字以上なら通過**して
  しまい、長さ 1〜9 の boundary が受理されていた。

multipart の boundary 長の下限は、boundary がフィールド値やファイル内容と
**衝突しにくい**ことを保証するための入力検証（防御的コントロール）である。
極端に短い／推測容易な boundary を許すと、攻撃者が制御するフィールド値の中に
区切り文字列が出現してパートが途中で終端され、後続バイトが新たなパートヘッダ／
パートとして再解釈される **multipart のパラメータ・スマグリング**につながり得る。

`formDataToStream` は `package.json` の `exports` で
`./unsafe/helpers/formDataToStream.js` として公開 API になっており、
呼び出し側が `options.boundary` を直接渡せるため、この緩和は実際に到達可能な
攻撃面である。

## どう直したか (The fix)

下限を、エラーメッセージおよび HTTP アダプタの抽出正規表現が示す本来の契約
（10〜70 文字）に一致させる、最小限の 1 文字修正:

```js
// 修正後
if (boundary.length < 10 || boundary.length > 70) {
  throw Error('boundary must be 10-70 characters long');
}
```

正本の修正はソースである `lib/helpers/formDataToStream.js`。
`dist/` は `.gitignore` 済みのビルド成果物（`npm run build` で再生成される）で
コミット対象外のため、コミットにはソースのみを含める。なお出荷 CJS
（`dist/node/axios.cjs`、CJS の `require` エントリ）の該当行にも作業ツリー上で
同一の 1 行修正を当て、ソースと整合させてある。

### 検証

- 修正後、長さ 1 / 9 / 71 の boundary は
  `boundary must be 10-70 characters long` で**拒否**、長さ 10 / 70 および
  デフォルト生成 boundary は検証を**通過**することを確認。
- 既存ユニットテスト（`npm test` = `vitest run`）を実行。FormData/multipart
  関連テストは全て成功。残った失敗は fetch アダプタの**ネットワーク依存テスト**
  （`should support params` / `should support a timeout`）のみで、これらは
  本修正と無関係（実行ごとに成否が変わるフレーキー／環境依存。main ブランチでも
  同様に発生）であり、`formDataToStream` には一切触れていない。

## なぜこれが最も重大だと判断したか (Why most severe)

コードベースを精査した結果、axios の既知の脆弱性に対する防御は概ね正しく
実装・強化されていることを、コードリーディングと**実機検証**の両方で確認した:

- 絶対 URL / プロトコル相対 URL 経由の SSRF（`buildFullPath` /
  `isAbsoluteURL` / `combineURLs`, `allowAbsoluteUrls`）— OK
- ブラウザ XSRF トークンの同一オリジン制限（CVE-2023-45857）— OK
- プロトタイプ汚染対策（`utils.merge` / `mergeConfig` / `formDataToJSON` の
  `__proto__`・`constructor`・`prototype` ガード）— 実機検証で汚染なしを確認
- リクエストヘッダの CRLF インジェクション拒否（`AxiosHeaders`）— 実機検証で
  拒否を確認
- `data:` URI デコードによる DoS（CVE-2025-58754, `estimateDataURLDecodedBytes`
  と `maxContentLength` チェック）— 推定値は常に実デコード量以上（過小評価による
  バイパス無し）を実機検証
- TLS 検証の無効化・ReDoS は見当たらず

これらが全て健在である一方、**唯一**、本来の安全な仕様（エラーメッセージと
HTTP アダプタの契約が共に下限 10 を示す）から逸脱し、セキュリティ上の入力検証が
弱められていたのがこの boundary 長チェックだった。既存テストでは 1〜9 文字の
boundary を一切検証していないためテストをすり抜けて潜在化しており、公開 API
（`unsafe` エクスポート）から到達可能な multipart スマグリングの足がかりとなる。
したがって、精査の結果見つかった中でこれを最も重大な問題と判断し、修正した。
