[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# BLANK STORE — design-stationery-mono

> **"Maximum focus through minimum tools."**

A design study of a simple, student-targeted stationery shop, executed under the **monochrome + one accent** theme. Pure white and ink black with a single vivid yellow as the only color signal.

## Overview

| | |
|---|---|
| **Brand** | BLANK STORE |
| **Theme** | Monochrome + 1 |
| **Live Site** | [design.stationery-mono.riumu.net](https://design.stationery-mono.riumu.net/) |

## Design Concept

- **Color**: White `#FFFFFF` × ink `#0A0A0A` × vivid yellow `#EAFF00`. Body text `#333333`, captions `#5C5C5C`; `#DCDCDC` is for decorative lines only
- **Typography**: DM Sans, with Noto Sans JP for Japanese (400 / 500 / 700)
- **Aesthetic**: Lines, whitespace, zero decoration. No photos — SVG line drawings only
- **UX**: 6 selected items, 4 category tiles that jump to a matching item, single quote, brief store info
- **Header & menu**: One 64px row. Under 600px the links open as a single white sheet from the header's lower edge
- **Buttons**: 46px or taller, weight 700, square corners. The menu button is the only one
- **Signature motion**: A black line under the header extends step by step to the section in view

## Tech

- Pure HTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN
- No framework, no build step

## Spec

See [spec.md](./spec.md) and [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md).

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-stationery-mono
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-stationery-mono
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-stationery-mono`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

stationery study — 1 of 4. Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# BLANK STORE — design-stationery-mono（日本語）

> **「最小限のもので、最大限の集中を。」**

シンプルな学生向け文房具サイトの研究、**モノクローム＋1色**テーマで実装した架空店舗です。白×黒に蛍光黄1色だけを差し色として置き、線と余白だけで店を構築しました。

## 概要

| | |
|---|---|
| **ブランド** | BLANK STORE |
| **テーマ** | モノクローム＋1色 |
| **公開URL** | [design.stationery-mono.riumu.net](https://design.stationery-mono.riumu.net/) |

## デザインコンセプト

- **カラー**: 白 × インクブラック × 蛍光黄。本文は `#333333`、添え書きは `#5C5C5C`、`#DCDCDC` は飾りの線だけ
- **フォント**: DM Sans（日本語は Noto Sans JP。太さは 400・500・700）
- **世界観**: 線・余白・装飾ゼロ。写真は使わず、SVG の線画だけ
- **UX**: 選定商品6点、合う商品へ飛ぶカテゴリ4区分、店主一言、最小限の店情報
- **頭の帯とメニュー**: 高さ 64px の 1 行。600px 未満は、帯の下の縁から白い紙が 1 枚下りてリンクが出る
- **ボタン**: 高さ 46px 以上、太さ 700、角は丸めない。いまはメニューのボタンだけ
- **この店の動き**: 帯の下の黒い線が、いま見ている節まで 1 段ずつ伸びる

## 技術

- 純粋なHTML + CSS Custom Properties + Vanilla JS
- Google Fonts CDN、ビルド不要

## 仕様書

詳細は [spec.md](./spec.md) を参照。設計判断の経緯は [DESIGN_LEARNINGS.md](./DESIGN_LEARNINGS.md) に。

## シリーズ

文房具デザイン研究シリーズ4作のうち1作。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。
