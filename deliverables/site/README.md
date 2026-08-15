# FOX WORLD English School — リニューアルサイト

神戸・六甲道の英会話教室「FOX WORLD English School（フォックスワールド英会話）」の
静的サイト一式です。**素のHTML/CSS/JSのみ**で、ビルドツール・外部CDN・外部フォント・
外部スクリプトへの参照は一切ありません。フォルダをそのままダブルクリックで開いて動作します。

## ファイル構成

```
fox_site/
├── index.html        TOP
├── teachers.html     講師紹介
├── course.html       コース・料金
├── event.html        イベント（準備中の空状態ページ）
├── access.html       アクセス
├── contact.html      お問い合わせ
└── assets/
    ├── style.css     共通CSS（デザイントークン + 全ページのスタイル）
    └── main.js       モバイルメニュー開閉・フェードイン（JSなしでも成立）
```

## デザイン方針

- **白ベース + ニュートラルグレー**を基調に、余白を大きくとった清潔感のあるレイアウト。
  ターゲット（子どもを通わせたい保護者・社会人の学び直し）に向け、奇抜さより
  「安心感・可読性・信頼感」を優先しています。
- ロゴ由来の**虹色グラデーション（ピンク→オレンジ→イエロー→グリーン→ブルー→パープル）**は
  面で使わず「ポイント」に限定：
  - ヘッダー下・フッター上の 2〜3px のヘアライン
  - 見出し上の eyebrow（小さなグラデーションバー）
  - ヒーロー見出しの下線マーカー
  - アウトラインボタン・注目カードのグラデーションボーダー
  - 現在ページを示すナビ下線、講師の引用の左ボーダー
- ヘッダーのロゴは画像がなくても成立するよう、筆記体系システムフォント
  （Snell Roundhand / Brush Script MT / Segoe Script）+ グラデーションテキストのCSSロゴに
  しています。実ロゴ画像（logo.jpg 相当）が用意でき次第、`.brand` 内を `<img>` に
  差し替え可能です。
- CTAは「まずは体験レッスン（1回2,000円）」を軸に、ヘッダー・TOP・COURSE・各ページ末尾の
  CTAバンド・フッターに配置。電話は `tel:`、メールは `mailto:` リンクです。
- モダンUIの実装要素：CSS変数によるトークン設計、`clamp()` によるタイポグラフィスケール、
  角丸カード + 控えめなシャドウ、`aspect-ratio` によるレイアウト固定、
  `prefers-reduced-motion` を尊重した IntersectionObserver の軽いフェードイン、
  スティッキーヘッダー（backdrop-filter）。ダークモードは仕様どおり非対応（白基調で統一）。

## フォント

外部フォントは使わず、システムフォントスタックで組んでいます。

- 本文・見出し: `system-ui, -apple-system, "Hiragino Sans", "Noto Sans JP", "Yu Gothic", "Meiryo", sans-serif`
- ロゴ（筆記体 "fox"）: `"Snell Roundhand", "Brush Script MT", "Segoe Script", cursive`
- プレースホルダのラベル: `ui-monospace, "SF Mono", Menlo, Consolas, monospace`

## カラーパレット（assets/style.css の `:root` で定義）

| トークン | 値 | 用途 |
|---|---|---|
| `--ink` | `#1e2530` | 本文・見出し・フッター背景・プライマリボタン |
| `--ink-soft` | `#4d5866` | 補助テキスト |
| `--ink-faint` | `#6b7686` | キャプション・ラベル |
| `--bg` / `--bg-soft` / `--bg-mist` | `#ffffff` / `#f7f8fa` / `#f1f3f6` | 背景の3段階 |
| `--line` / `--line-strong` | `#e5e8ee` / `#d4d9e2` | 罫線・ボーダー |
| `--accent` | `#b23064` | リンク・タグ（白地でコントラスト比 約6:1） |
| `--fox-pink` 〜 `--fox-purple` | `#e0447c` `#ef7a2e` `#d9a412` `#2f9e57` `#3373dd` `#8a55e0` | 虹色グラデーションの構成色・アイコン背景 |
| `--rainbow` | 上記6色の `linear-gradient` | アクセント専用（ヘアライン・下線・ボーダー） |

## 画像プレースホルダ一覧（差し替えが必要な箇所）

すべて `(Picture_of_*)` 形式のラベル付きコンテナ（薄グレー地 + 破線ボーダー）です。
**差し替え方法**: `.ph` の `<div>` の中に `<img src="..." alt="...">` を入れるだけで、
`aspect-ratio` と `object-fit: cover` によりレイアウトは崩れません（ラベルの `<span>` は削除）。

| プレースホルダ名 | ページ / 用途 | 推奨サイズ・比率 | 元サイトの対応ファイル |
|---|---|---|---|
| `(Picture_of_classroom)` | index.html ヒーロー画像（レッスン風景） | 4:3（約1200×900px） | top.jpg（804×764・教室で先生が子どもたちにカードゲームで教えている写真） |
| `(Picture_of_kids_class)` | index.html こどもクラス紹介カード | 3:2（約900×600px） | なし（新規に撮影を推奨） |
| `(Picture_of_private_lesson)` | index.html プライベートレッスン紹介カード | 3:2（約900×600px） | なし（新規に撮影を推奨） |
| `(Picture_of_building)` | index.html アクセス導線 / access.html 建物外観 | 4:3（約1200×900px） | なし（建物外観の撮影を推奨） |
| `(Picture_of_map)` | access.html 地図エリア | 16:9（約1280×720px） | 元サイトはGoogleマップのiframe埋め込み |
| `(Picture_of_teacher_Andrew)` | teachers.html アンディ先生 | 1:1（約800×800px） | andi.jpg（1100×1000） |
| `(Picture_of_teacher_Quentin)` | teachers.html クエンティン先生 | 1:1（約800×800px） | なし |
| `(Picture_of_teacher_Conrad)` | teachers.html コンラッド先生 | 1:1（約800×800px） | なし |
| `(Picture_of_owner_Akiko)` | contact.html 担当アキコ（円形・116px表示） | 1:1（約400×400px） | なし |

ヘッダー/フッターのロゴはCSSテキストロゴのため差し替え必須ではありませんが、
元サイトの logo.jpg（590×357・レインボーの筆記体 fox ロゴ + 地球の線画）を使う場合は
`.brand` 内に `<img>` を配置してください。contact.jpg（590×357）は今回のデザインでは未使用です。

## 実運用時の差し替えメモ

- **Googleマップ**: access.html の `(Picture_of_map)` プレースホルダは、実運用時に
  Googleマップの埋め込み `<iframe>` に差し替えてください（オフライン納品のため
  今回は外部リクエストが発生するiframeを入れず、「Googleマップで見る」の
  外部リンクのみ設置しています）。
- **規約PDF**: course.html から `terms.pdf` へリンクしています。同名のPDFを
  `index.html` と同じ階層に配置してください（本納品には含まれていません）。
- **お問い合わせフォーム**: contact.html のフォームは見た目のみ（全フィールド
  `disabled`、送信先バックエンドなし）。フォームを稼働させる場合は `action` に
  送信先を設定し、`disabled` を外して「準備中」の注意書きを削除してください。

## アクセシビリティ / 品質

- 各ページ 1つの `<h1>`、正しい見出し階層、`aria-current="page"`、スキップリンク、
  `:focus-visible` のフォーカスリング、AA以上のコントラスト比。
- プレースホルダには `role="img"` + 日本語の `aria-label`（「〜の写真（準備中）」）。
- レスポンシブ: 375px〜1440px。960px以下はハンバーガーメニュー
  （JS無効時はナビを常時展開表示するフォールバック付き）。960px前後でナビが折返して
  崩れるのを避けるため、ハンバーガーへの切替を768pxではなく960pxにしている。
- `body { overflow-x: clip; }` でヒーローの装飾グラデーションのはみ出しによる
  横スクロールを防止（`clip` はスクロールコンテナを作らないので sticky ヘッダーを壊さない）。
- 外部リソースの読み込みなし（唯一の外部URLは「Googleマップで見る」への遷移リンク）。
