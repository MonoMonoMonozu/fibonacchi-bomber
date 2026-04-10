# フィボナッチぼんばー 💥

**デザイン数学、時々プロレス**

> 街の中に、自然の中に、芸術の中に——数学は静かに、いつもそこにいた。

---

## これは何？

デザインの中に潜む数学の法則を、20のエピソードで体験する学習アプリです。
各エピソードは「デザイン事例 → 数学の接続 → プロレスネタ → AIとの対話」という4ステージで構成されています。

Quest Queries（QQ）Mathematics Series Vol.01

---

## 特徴

- **プロレスゲート** — 数学の話のあとに突然プロレスネタが登場。読まないと次に進めません。
- **AIとの対話** — 各エピソード末尾でシュタルク（AI）が身の回りの事例を問いかけます。
- **図鑑コレクション** — 読んだエピソードが「数学デザイン図鑑」としてストックされます。
- **卒業試験** — 最終章の試験問題は、一問残らず全部プロレスです。

---

## エピソード一覧

| # | タイトル | キーワード |
|---|---------|-----------|
| 01 | 黄金比 | パルテノン神殿・Appleロゴ・四の字固め |
| 02 | 白銀比（大和比） | 法隆寺・ドラえもん・A4用紙・帆布 |
| 03〜20 | 近日公開 | — |

---

## 使い方

### claude.ai Artifacts で動かす場合
APIキーの入力不要。そのまま動作します。

### GitHub Pages で動かす場合

1. `fibonacci-bomber-v2.html` をリポジトリに配置
2. タイトル画面の「ANTHROPIC API KEY」欄に APIキーを入力して SAVE
3. APIキーはブラウザの localStorage に保存されます

```
https://api.anthropic.com/v1/messages
model: claude-sonnet-4-20250514
```

---

## 技術スタック

- **Single-file HTML** — Vanilla JS、外部ライブラリなし
- **Anthropic API** — claude-sonnet-4-20250514（AIとの対話部分）
- **フォント** — Cormorant Garamond / Noto Sans JP / DM Mono（Google Fonts）
- **デプロイ** — GitHub Pages

---

## ファイル構成

```
/
├── fibonacci-bomber-v2.html   # アプリ本体（全機能1ファイル）
└── README.md
```

---

## クレジット

- **企画・ディレクション** — MASAKI（セナリ学院）
- **コンテンツ・プロレスネタ** — Shultark（Gemini）
- **UI・実装** — Fern（Claude）

Quest Queries / セナリ学院 © 2026
