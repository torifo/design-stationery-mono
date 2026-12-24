---
name: design-stationery-mono
description: "stationery brand landing-page design study — 'mono' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'mono'-style stationery brand site aesthetic. Maximum focus through minimum tools. stationery brandの「mono」テーマLPのデザイン参照スキル。"
---

# design-stationery-mono

A landing-page **design study** for a fictional **mono**-theme stationery brand (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「mono」テーマのstationery brand LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'mono'-style stationery brand site — match its palette, typography and layout discipline.
- **JP:** 「mono」系のstationery brandサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, design tokens (CSS custom properties in `<style>`) and a short inline script
- `spec.md` — measured rules: buttons, header, spacing, text colors, wrapping, the signature motion
- `DESIGN_LEARNINGS.md` — why it is built this way
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | BLANK STORE |
| **Theme** | Monochrome + 1 |
| **Live Site** | `design.stationery-mono.riumu.net` |

### Design Concept
- **Color**: White `#FFFFFF` × ink `#0A0A0A` × vivid yellow `#EAFF00`. Body text `#333333`, captions `#5C5C5C`; `#DCDCDC` is for decorative lines only
- **Typography**: DM Sans, with Noto Sans JP for Japanese (400 / 500 / 700)
- **Aesthetic**: Lines, whitespace, zero decoration. No photos — SVG line drawings only
- **UX**: 6 selected items, 4 category tiles that jump to a matching item, single quote, brief store info
- **Header & menu**: One 64px row. Under 600px the links open as a single white sheet from the header's lower edge
- **Buttons**: 46px or taller, weight 700, square corners. The menu button is the only one
- **Signature motion**: A black line under the header extends step by step to the section in view

### 概要
| | |
|---|---|
| **ブランド** | BLANK STORE |
| **テーマ** | モノクローム＋1色 |
| **公開URL** | `design.stationery-mono.riumu.net` |

### デザインコンセプト
- **カラー**: 白 × インクブラック × 蛍光黄。本文は `#333333`、添え書きは `#5C5C5C`、`#DCDCDC` は飾りの線だけ
- **フォント**: DM Sans（日本語は Noto Sans JP。太さは 400・500・700）
- **世界観**: 線・余白・装飾ゼロ。写真は使わず、SVG の線画だけ
- **UX**: 選定商品6点、合う商品へ飛ぶカテゴリ4区分、店主一言、最小限の店情報
- **頭の帯とメニュー**: 高さ 64px の 1 行。600px 未満は、帯の下の縁から白い紙が 1 枚下りてリンクが出る
- **ボタン**: 高さ 46px 以上、太さ 700、角は丸めない。いまはメニューのボタンだけ
- **この店の動き**: 帯の下の黒い線が、いま見ている節まで 1 段ずつ伸びる

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step

## How to apply / 適用方法
1. Reuse the custom properties in the `<style>` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules below.

## 流用するときの決まり / Rules when reusing
- **黄色は合図だけ / Yellow is a signal**: 強調する語・押した所・着いた商品・商品の絵の差し色にだけ使い、面積を小さく保つ。文字の色にはしない。 / Use it only for the emphasized word, pressed or hovered parts, the item you arrived at, and small accents in the drawings. Never as a text color.
- **折り返しは自分で決める / Decide the line breaks**: 見出しは `<br>` と `.ph` で語のまとまりごとに折る。本文は `word-break:keep-all` と `<wbr>`。`auto-phrase` は使わない。 / Break headings by phrase with `<br>` and `.ph`; break body text with `word-break:keep-all` and `<wbr>`. Do not use `auto-phrase`.
- **メニューは白い紙 1 枚 / The menu is one white sheet**: `popover` を `translate` と `clip-path` で同じ量だけ動かし、帯の下の縁から下ろす。影・角丸・色の地は付けない。 / Move the `popover` with `translate` and `clip-path` by the same amount so it slides out from the header's lower edge. No shadow, no rounded corners, no tinted background.
- **動きは帯の線 1 か所 / One signature motion**: ほかは下線と色の変化だけにし、スクロールで現れる演出は足さない。 / Everything else is an underline or a color change. No scroll reveals.
- **左端と列数をそろえる / Align edges and columns**: 帯・節・フッターは同じ `--gut` から作る。一覧は点数が割り切れる列数にする（6 点なら 2 列か 3 列）。 / Build the header, sections and footer from the same `--gut`. Pick a column count that divides the number of items (2 or 3 for six).
- **押せないものをボタンの形にしない / Do not dress up what cannot be pressed**: 枠で囲んだ文字や、持ち上がる動きは付けない。 / No outlined labels and no hover lift on static content.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
