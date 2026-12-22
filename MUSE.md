# MUSE 用ガイド ｜ MOMIJI Design Lens 0.3.0-rc.2

目的に沿った構図の比較、文字の読みやすさ、商品の見切れの確認を支援します。試用版で、MUSE での実機検証はまだです。

## 導入条件

Linux x86_64 で、外部ファイルの取得とローカル実行が許可されている環境が必要です。Mac 用アプリではありません。URL は説明書です。MCP 接続先の URL ではありません。

1. 利用者が導入を希望した場合に、実行環境と権限を確認してください。導入できない場合は、満たせない条件を伝えてください。
2. [配布 ZIP](https://github.com/momiji-project/design-lens/releases/download/v0.3.0-rc.2/MOMIJI-Design-0.3.0-rc.2-public-linux-amd64.zip) を取得し、SHA-256 が次の値と一致することを確認してください。一致しなければ実行しません。

   `a7f4a6bfb7383753883ab088bf66c50436602bdc1facc9162579fb584988f33d`

3. 新しい作業用フォルダに展開し、`MOMIJI-Design-0.3.0-rc.2` 内で `./momiji-design --self-check` を実行します。
4. MCP に接続する場合は、クライアントで新規の stdio サーバーを選び、実行ファイルの絶対パスをコマンドに指定します。引数は不要です。既存サーバーは残してください。

## 使い方

- `design_direct` で目的に合う構図を3案出し、編集ツールで試作します。
- `design_compare` で最大4案を比べ、目的に照らして採用の理由を説明します。
- `design_review` で文字の位置と背景の明暗を確認します。
- `design_clearance` で各コマの座標から商品の見切れや帯との重なりを調べます。

画像や動画のパスを直接渡す機能はありません。文字を載せる前の背景の縮小データや、商品の範囲などを用意します。修正と書き出しは別の編集ツールで行い、修正後に再測定します。雰囲気や独自性は完成品を見て判断します。

[入力仕様](https://raw.githubusercontent.com/momiji-project/design-lens/main/guide/README.md) ・ [入力例](https://raw.githubusercontent.com/momiji-project/design-lens/main/guide/ART-DIRECTION.md)
