# なぞり帖

ペン字の美文字をなぞって練習する、自分用の Web アプリです。iPad mini と Apple Pencil で使う前提で作っています。

- 文章単位（縦書き・横書き）と 1 文字単位で練習できる
- お手本の書体：教科書体／美文字パターン1・2／手持ちのフォント
- 教材：古典・明治〜大正の文学（冒頭）、漢文、50音、自由入力（青空文庫の本文を貼り付け可）
- Goodnotes 用の PDF を作れる（iPad mini 画面サイズ／A4）。共有メニューから Goodnotes へ送れる
- ホーム画面に追加するとアプリのように開け、オフラインでも使える

## 公開URL

https://novatky-cyber.github.io/nazori-cho/

## ホーム画面への追加（iPad）

1. Safari で上の URL を開く
2. 共有ボタン →「ホーム画面に追加」
3. 一度ネットにつないだ状態で開いておくと、書体が裏で保存され、以後オフラインでも使えます

## 更新するとき

`index.html` などを直したら、`sw.js` の `VERSION`（例：`nazori-v1` → `nazori-v2`）を上げてから push してください。上げないと、iPad に古い版が残ります。

## 構成

| パス | 中身 |
|---|---|
| index.html | アプリ本体 |
| manifest.webmanifest | ホーム画面用の設定（名前・アイコン・色） |
| sw.js | オフライン対応（Service Worker） |
| icons/ | アプリアイコン |
| fonts/ | 書体（Klee One、Zen Kurenaido。SIL Open Font License） |
| vendor/ | PDF 作成ライブラリ jsPDF 2.5.1（MIT License） |

## データの保存場所

練習の記録や設定は、その端末のブラウザ（このサイト専用の保存領域）にだけ保存されます。別の端末や、Claude 上の版とは共有されません。
