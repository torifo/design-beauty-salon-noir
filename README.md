# MAISON D&rsquo;OMBRE — beauty-salon/noir

design シリーズ第 8 弾「高級感漂う美容サロン」の `noir` ペルソナ実装。
架空の高級美容メゾン **MAISON D&rsquo;OMBRE**（メゾン・ドンブル、影の館）— ヘアとスパを統合した「夜のメゾン」。

- **Domain**: `design.beauty-salon-noir.riumu.net`
- **Theme**: 温度のある黒 × アンティーク真鍮 × アイボリーで、夜だけ灯る美の儀式
- **Status**: 架空ブランド — デザイン研究作品（実在しません）

## ペルソナの輪郭

- 高所得層の女性、夜に静かに整えにいく場所を探す層
- 日中の白いサロンとは別軸として「夜の儀式としての美」を扱う
- 顔写真を排し、蝋燭・ガラス器・首筋・手・道具で品位を保つ
- 営業時間 14:00–24:00（最終受付 22:00）を構造的に明示

## 設計の核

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

## セクション構成

- **Hero** — *Par la nuit.* 夜のために、整える。蝋燭の灯
- **La Maison** — メゾンの哲学と建築素材（黒大理石・革・真鍮）
- **Le Rituel** — 来館 20:00 から退館 23:00 までの 5 ステップ
- **Les Soins** — ヘア／スパ／頭浸浴／フェイシャル等 6 項目
- **Les Artisans** — 顔を映さない職人紹介（手と道具のみ）
- **Les Heures** — 14:00–24:00 を視覚的に強調
- **Footer** — *Par la nuit, la beauté.*

## ファイル

```
noir/
├── index.html           — シングルファイル実装
├── spec.md              — 仕様書
├── README.md            — 本書
├── DESIGN_LEARNINGS.md  — 実装知見
├── .nojekyll            — GitHub Pages 用
└── CNAME                — design.beauty-salon-noir.riumu.net
```

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-beauty-salon-noir
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-beauty-salon-noir
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-beauty-salon-noir`). / エージェント再起動後、`description` に基づき自動マッチします。

## 同シリーズ

- [`ivoire`](https://github.com/torifo/design-beauty-salon-ivoire) — 銀座白基調メゾン
- [`rouge`](https://github.com/torifo/design-beauty-salon-rouge) — フレンチ・ベルベット
- [`wabi`](https://github.com/torifo/design-beauty-salon-wabi) — 和モダン・侘び寂び

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
