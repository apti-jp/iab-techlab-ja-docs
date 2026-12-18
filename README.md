# iab-techlab-ja-docs

IAB Tech Lab の仕様書を英語原文と日本語訳で公開する [Mintlify](https://mintlify.com/) サイトのソースです。公開先: https://iab-docs.apti.jp/

翻訳: Advertisers and Publishers Transparency Initiative (APTI) / 原著者: IAB Tech Lab / ライセンス: [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)。翻訳は IAB Tech Lab の公式なものではありません。

## ディレクトリ構成

```
docs.json            Mintlify の設定とナビゲーション（Japanese / English タブ）
docs/intro.md        トップページ（日本語）。/ から /docs/intro にリダイレクト
docs/en/intro.md     トップページ（英語）
docs/en/<spec>.md    英語原文
docs/ja/<spec>.md    日本語訳
docs/<lang>/<spec>/  図版がある仕様は <lang>.md と images/ をフォルダにまとめる
scripts/             ローカルプレビュー用スクリプト
```

## 仕様を追加するとき

1. 英語原文を `docs/en/` に、日本語訳を `docs/ja/` に同じファイル名で置きます（図版がある場合はフォルダ構成）。
2. 各ファイルのフロントマターに `title` と `description` を書きます。日本語版の冒頭には「このドキュメントについて」の表（翻訳・原著者・原文・ライセンス）を入れます。
3. `docs.json` の両方のタブに同じグループ・順序でページを追加します。
4. `docs/intro.md` と `docs/en/intro.md` の収録ドキュメント一覧を更新します。

## ローカルでのプレビューと確認

```bash
npm start                         # Mintlify の開発サーバーを起動（CONDUCTOR_PORT + 1、既定は 3001）
npx mintlify@latest broken-links  # リンク切れの確認
```
