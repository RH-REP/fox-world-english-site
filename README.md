---
tags: [commission, web, english-school]
---

# FOX WORLD English School サイトリニューアル

六甲道の英会話教室「FOX WORLD English School（フォックスワールド英会話）」のWebサイトを、現代風のデザインで作り直した案件。

## 状態

- 2026-08-15: 旧サイトの内容を引き継いだリニューアル版一式を制作。`deliverables/site/` に納品物。未レビュー・未公開。

## 依頼・運営

- 教室連絡先: アキコ / foxeikaiwa@gmail.com / 080-6205-4563
- 運営: 神戸グッドビジュアル合同会社 橋本 遼 / kobe.good.visual@gmail.com

## 元データの所在

旧サイト一式（HTML/CSS/画像/規約PDF/経理資料）は `~/Desktop/private/Fox/` にあり、**このフォルダには複製していない**。

| 場所 | 内容 |
| --- | --- |
| `~/Desktop/private/Fox/html/` | 旧サイト本体。`index/teacher/course/event/access/contact.html`、`css/`、`images/`、`icon/`、`terms.pdf`、`.htaccess` |
| `~/Desktop/private/Fox/ichiji/` | 一時金・同意書・取引関係の書類 |
| `~/Desktop/private/Fox/salary/` | 2021・2022年の給与関係 |

旧サイトは PHP の `include` でヘッダーを共有する構成（`<?php include("header.html"); ?>`）だった。リニューアル版は素のHTMLに変更している。

## 構成

| フォルダ | 内容 |
| --- | --- |
| `deliverables/site/` | リニューアル版のサイト一式。ブラウザで `index.html` を開けばそのまま確認できる |
| `notes/` | 制作方針・判断のログ。`2026-08-15_renewal.md` が今回の制作ログ |
| `references/` | 依頼元から受け取った資料（現状は元データを複製していないため空） |
| `work/` | 途中生成物。`screenshots/` に各ページの表示確認キャプチャ（1280px幅） |
| `archive/` | 旧案 |

## 次にやること

- 画像プレースホルダ（`(Picture_of_*)`）の差し替え素材を依頼元に依頼する。必要な素材の一覧は `deliverables/site/README.md` の表を参照。
- ACCESS ページの地図は外部リクエストを避けてプレースホルダにしてある。公開時に Googleマップの iframe を入れる。
- CONTACT のフォームは見た目のみ。実運用するなら送信先の仕組みを決める。
