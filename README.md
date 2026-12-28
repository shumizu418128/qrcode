# QRコード生成

[qr.tari3.cc](https://qr.tari3.cc/) で文字列を入力すると、QRコードと入力内容が自動で表示されます。[?qr=Hello](https://qr.tari3.cc/?qr=Hello) のように URL で指定することもできます。特殊文字を含む場合は値を URL エンコードしてください。

QRコードはブラウザ内で生成します。文字列は URL や閲覧履歴に残るため、秘密情報の入力は避けてください。

## 開発

public/index.html 単体で動作します。QRコード生成には [qrcode 1.5.4](https://github.com/soldair/node-qrcode) の core モジュールを同梱しています。MIT ライセンスは HTML 内に記載しています。

ローカル確認には npx wrangler dev、Cloudflare Workers への公開には npx wrangler deploy を使用します。

