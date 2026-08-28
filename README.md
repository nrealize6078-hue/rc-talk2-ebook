# REALIZE CLUB Ver.2 営業トーク集 ｜ 電子書籍版

社員の人生まで、本気で考える会社へ。 ― 3 PARTS・全32ページ分のトーク台本。著者　大橋孝行

`index.html` と表紙画像 `cover.jpg` の2ファイルだけで動きます
（外部CSS・JS・Webフォント・CDNへの依存なし）。GitHub Pages に置くだけで公開できます。

## 公開手順（GitHub Pages）

```bash
git init
git add .
git commit -m "REALIZE CLUB Ver.2 営業トーク集 電子書籍版"
git branch -M main
git remote add origin https://github.com/<ACCOUNT>/<REPO>.git
git push -u origin main
```

そのあと **Settings → Pages** で Source = `Deploy from a branch` /
Branch = `main` / フォルダ = `/ (root)` を選ぶと公開されます。

## 仕様

| 項目 | 内容 |
|---|---|
| 目次 | 画面上部に固定。「目次」ボタンで全32ページを PART ごとに一覧できます |
| 現在地 | 上部バーにページ番号（P1〜P32）と見出しを表示。金色のバーが読了率を示します |
| 話す言葉 | 原稿の改行は句読点・文節ごとなので、つないで段落に組んでいます |
| 演出指示 | 【間】【ページを見せる】などは、金色の点がついた囲みで本文と区別しています（24か所） |
| PC表示 | 左に追従する目次サイドバー＋右に本文 |
| スマホ表示 | 目次はボタンから全画面で開閉。ノッチ／ホームバー（safe-area）を避けて配置 |
| 対応端末 | iOS Safari / Android Chrome / PC各ブラウザ。375px幅から横スクロールなしで読めます |

※ 社内・加盟店向けのため、検索エンジンには載せない設定です
（`noindex,nofollow` と `robots.txt`）。

## 更新方法

元データは `../work/source.docx`。差し替える場合は `work/` で次を実行します。

```bash
python parse.py
python build_web.py
python build_pdf.py
python audit.py
```
