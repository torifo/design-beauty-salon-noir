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
- `index.html` — the whole page in one file: design tokens (`:root` in the `<style>` block), layout, markup, and vanilla JS at the end / 1 枚で完結。CSS の変数は `<style>` の `:root`、JS は末尾
- `spec.md` — requirements, design decisions, button & layout rules, photo list / 仕様・設計判断・ボタンと配置の決まり・写真の一覧
- `DESIGN_LEARNINGS.md` — what to carry into the next build / 次に作るときに効くこと
- `README.md` — brand context and series links / 店の背景とシリーズ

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
| 配色 | near-black `#0e0a08` + 真鍮 `#b8a47a` + アイボリー `#ebe6da`。本文と補足の文字は `#a89f91`、`#6a5e44` と `#3a3a3a` は線だけ |
| 書体 | Playfair Display + Noto Serif JP (500+) + Inter (補助) |
| コピー | フランス語見出し + 日本語小見出し + 日本語本文の三層 |
| 配置 | 左端は 1 本、右の列は 58% の線にそろえる。節の間隔は 8rem、狭い画面は 4.5rem |
| ボタン | 文字 16px・高さ 50px と 14px・46px の 2 つ。太さ 500・角丸 0。真鍮の塗りは予約の 1 つだけ |
| 頭の帯 | 1024px 以上は横並び。それ未満は店名と「メニュー」の 1 行で、暗い幕から行き先が 1 行ずつ浮かぶ |
| Hover | 真鍮 hairline が左から右へ伸びる + 文字色変化のみ |
| Motion | 0.8 秒のフェードインと、蝋燭の灯の呼吸（8 秒で 1 往復、押すと止まる）。`prefers-reduced-motion` 完全対応 |
| 写真 | 顔を映さない — 蝋燭・夜の広間・ガラス器・手・道具。暗がりに人工の灯り |

## 流用するときの決まり / Rules when reusing
- **黒い写真は地に溶かす / Melt black photos into the page:** `contrast(1.25)` で背景を真っ黒に落とし、`mix-blend-mode: screen` で重ねる。置く節を `isolation: isolate` にし、間の要素に `z-index` を付けない。 / Crush the backdrop with `contrast(1.25)`, then blend with `screen`; isolate the section and keep `z-index` off the wrappers in between.
- **主役は罫線に立たせ、文字と並べる / Stand the subject on a hairline, beside the text:** 文字を写真に重ねない。狭い画面では文の幅を 14em に絞って右を空ける。 / Never run text over the candle; on phones cap the copy at 14em and leave the right side free.
- **文字の色と線の色を分ける / Text colors and line colors are separate:** `--brass-soft`・`--ash` は線だけ。文字は `--ink`・`--ink-mute`・`--brass`。真鍮の塗りは主ボタン 1 つだけ。 / `--brass-soft` and `--ash` are for lines only; the brass fill belongs to the single primary button.
- **和文は `word-break: keep-all` と `<wbr>` / Japanese breaks only at phrases:** 句読点と語の切れ目だけで折る。文を替えたら `<wbr>` も入れ直す。欧文の札は、狭い画面で字間だけを詰める。 / Re-place `<wbr>` when the copy changes; on phones tighten only the tracking of the small Latin labels.
- **メニューは同じ一覧を幕で開く / One nav list, two layouts:** `popover` の幕は地と同じ黒で塗り切る（透かすと下の文字が混ざる）。広い画面では同じ一覧を横に並べる。 / Paint the curtain fully opaque, and lay the same list inline on wide screens.
- **やらないこと / Avoid:** 顔写真・昼の白い部屋・商品名や別の作品の名前が写った写真、灯の呼吸を 2 か所以上に付けること、はみ出しを `overflow-x: hidden` で隠すこと。 / No faces, daylight rooms or photos showing product or franchise names; one breathing light only; never hide overflow with `overflow-x: hidden`.

## How to apply / 適用方法
1. Reuse the custom properties in `:root` of `index.html` (color / type / spacing tokens) as the design-system base.
2. Copy `index.html` layout as the starting structure, then swap brand name, content and photos.
3. Keep the palette, font pairing and layout discipline described above, and follow the rules when reusing.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
