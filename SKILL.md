---
name: design-beauty-salon-noir
description: "beauty salon landing-page design study — 'noir' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'noir'-style beauty salon site aesthetic. beauty salonの「noir」テーマLPのデザイン参照スキル。"
---

# design-beauty-salon-noir

A landing-page **design study** for a fictional **noir**-theme beauty salon (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「noir」テーマのbeauty salon LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'noir'-style beauty salon site — match its palette, typography and layout discipline.
- **JP:** 「noir」系のbeauty salonサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — full page markup
- `style.css` — design tokens (CSS custom properties) + layout
- `script.js` — vanilla JS (if present)
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### ペルソナの輪郭
- 高所得層の女性、夜に静かに整えにいく場所を探す層
- 日中の白いサロンとは別軸として「夜の儀式としての美」を扱う
- 顔写真を排し、蝋燭・ガラス器・首筋・手・道具で品位を保つ
- 営業時間 14:00–24:00（最終受付 22:00）を構造的に明示

### 設計の核
| 軸 | 採用 |
|---|---|
| 配色 | near-black `#0e0a08` + 真鍮 `#b8a47a` + アイボリー `#ebe6da` |
| 書体 | Playfair Display + Noto Serif JP (500+) + Inter (補助) |
| コピー | フランス語見出し + 日本語小見出し + 日本語本文の三層 |
| Hover | 真鍮 hairline が左から右へ伸びる + 文字色変化のみ |
| Motion | 0.8 秒のフェードイン、`prefers-reduced-motion` 完全対応 |
| 写真 | 顔を映さない — 蝋燭・ガラス器・首筋・手・道具のマクロ |

## How to apply / 適用方法
1. Reuse `style.css` custom properties (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
