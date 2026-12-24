# MAISON D'OMBRE — beauty-salon/noir Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-25
**Updated:** 2026-12-23

---

## 1. Overview

### Problem Statement
高所得層の女性は、日中の白く明るいサロンとは別軸として「夜に静かに整えにいく場所」を求めている。しかし国内の高級美容サロンの Web 表現は、白基調の自然光・笑顔・ビフォーアフター訴求にほぼ統一されており、「夜の儀式としての美」を扱う設計言語が空席になっている。暗背景に切り替えると、途端にナイトクラブ／ホストクラブ風の俗な装飾に転落してしまうため、「夜の格」を Web 上で成立させるのが極めて難しい。

### Goal
架空ブランド **MAISON D'OMBRE**（メゾン・ドンブル、影の館）を、ヘア × スパを統合した夜のメゾンとして実装する。Aman Spa の暗背景 × serif × 余白の品格を骨格にしつつ、Le Labo 的アポセカリ（薬種商）の道具感と、フランス語の小さな囁きで「下品にならない夜の美の儀式」を成立させる。利用者が「23時、ここに行けば自分が静かに整えられる」と感じる温度を、装飾ではなくタイポグラフィ・余白・蝋燭の灯だけで作る。

### Non-Goals
- 価格・割引キャンペーン・期間限定の前面化（高級メゾンの品位を損なう）
- ビフォーアフター訴求、施術前後の比較写真
- スタッフ全員集合の笑顔写真、顔の正面アップ
- 「予約はこちら」「今すぐ」のような直接的・煽り CTA
- カート／決済／オンライン入会フォーム（来店予約・お問合せのみ）
- 多色配色・グラデーション・ガラス効果・装飾的アイコン
- ナイトクラブ／バー的な装飾（ネオン、グリッター、装飾文字）

---

## 2. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | 34歳・外資コンサル女性・既婚 | 夜遅くに静かに整えられる場所を知りたい | 平日の終わりに自分を取り戻せる |
| US-02 | 38歳・経営者女性・独身 | ヘアとスパを同じ夜に同じ場所で受けたい | 移動時間と気持ちの切替コストを払いたくない |
| US-03 | 41歳・ブランド勤務女性 | サロンの「格」と「静けさ」を事前に確認したい | 場違いにならないか、騒がしくないか判断してから問合せできる |
| US-04 | 36歳・舞台関係者 | 顔写真や派手な広告ではなく、メゾンの哲学で選びたい | 信頼に値する場所だと自分で納得して通いたい |

---

## 3. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | 暗背景（near-black `#0e0a08`） × 真鍮 `#b8a47a` × アイボリー `#ebe6da` の 3 色基調。それ以外の色は使わない | P0 |
| FR-02 | ヒーローに「蝋燭の灯」または「ガラス器」または「首筋のシルエット」のいずれかの暗い写真 1 枚と、serif の短いフランス語＋日本語コピー | P0 |
| FR-03 | LE RITUEL（儀式）セクション：来館から退館までの夜の流れを 4〜5 ステップで提示（受付・浄め・施術・休息・送り出し） | P0 |
| FR-04 | LES SOINS（施術一覧）：ヘア／スパ／頭浸浴／フェイシャル等を最大 6 項目。各項目はフランス語名＋日本語小見出し＋短い説明 | P0 |
| FR-05 | LES ARTISANS（職人紹介）：顔写真は使わず、手・道具・後ろ姿のマクロ写真と、肩書き・修業歴の抽象タグのみで構成 | P0 |
| FR-06 | LA MAISON（メゾン紹介）：内装の暗い写真と、建築・素材（黒大理石・革・真鍮）の言及 | P0 |
| FR-07 | LES HEURES（営業時間）：14:00–24:00（最終受付 22:00）であることを強調し、「夜のメゾン」であることを構造的に明示 | P0 |
| FR-08 | RÉSERVATION：「ご予約」「お問合せ」の丁寧な招きの言葉のみ。電話とメールは予約の欄（`#reservation`）1 か所だけに置き、最初の画面の主ボタン・ナビ・フッターはそこへ飛ばす | P0 |
| FR-09 | ナビは固定上部。1024px 以上は行き先を横に並べ、それ未満は店名と「メニュー」の 1 行にして、暗い幕で開く。リンクに触れたときだけ真鍮色の細い下線（1px）が左から伸びる | P1 |
| FR-10 | スクロール時のフェードイン（IntersectionObserver、0.8 秒）。視差スクロール禁止、`prefers-reduced-motion` 完全対応 | P0 |
| FR-11 | 840px 以下で左右に分けた節を縦に積み、LE RITUEL は時刻軸の縦リストに変形。施術と職人の一覧は 640px 以下で 1 カラム | P0 |
| FR-12 | フッターに小さく "Par la nuit, la beauté."（夜によって、美は）の一文 | P1 |

---

## 4. Key Design Decisions

| Decision | Chosen | Rationale | Rejected |
|----------|--------|-----------|----------|
| 基調色 | near-black `#0e0a08` + 真鍮 `#b8a47a` + アイボリー `#ebe6da` | 温度のある黒（赤茶寄り）で、メゾンの革・木・蝋燭の暖かさを示唆。純黒 `#000` は冷たく重い | 純黒 #000、ネイビー、ダークブラウン |
| アクセント | くすんだ真鍮 1 色のみ | ピカピカの金は成金的になる。経年したアンティーク真鍮で「静かな格」と「夜の灯」を両立 | 純金、ローズゴールド、銀 |
| 補助色 | ash `#3a3a3a` とくすんだ真鍮 `#6a5e44` は線だけに使用。本文と補足の文字は `#a89f91` | 線の色は地との差が 1.6〜3.1:1 で、文字にすると読めない。文字は 4.5:1 以上を守る | 暗背景上にグレー文字を多用 |
| 見出し書体 | Didot or Playfair Display（serif） | 高コントラストのモダン・セリフ。Vogue 等のメゾン媒体由来の格。ディスプレイサイズで細い縦線が映える | Cormorant（甘い）、Bodoni（硬すぎ）、Sans 全般 |
| 和文見出し | Noto Serif JP（Weight 500 以上） | 明朝の格と暗背景上での視認性を両立。500 未満だと暗背景で痩せる | Yu Mincho（Web 配信に不安）、ゴシック系全般 |
| 本文書体 | Inter（補助） | フランス語・英語・数字のメタ情報・営業時間など事実情報の可読性のため。見出しには絶対使わない | 本文も serif で統一（情報の手触りが平坦になる） |
| 装飾 | 真鍮の hairline（1px）と過剰な余白のみ。例外は蝋燭のまわりの灯り | Aman の "Less but precious"。装飾の多さではなく余白・素材・タイポグラフィで格を作る | 罫線多用、グラデーション、ガラス効果、装飾アイコン |
| コピー言語 | フランス語見出し＋日本語小見出し＋日本語本文の三層 | フランスのメゾン由来の格と、日本人ユーザーの理解可能性を両立。英語より声が低く落ち着く | 英語のみ、フランス語のみ、日本語のみ |
| 写真 | 顔を映さない（首筋・後ろ姿・手・道具・蝋燭・ガラス器・髪のシルエット）。使うのは、写っているものを目で見て、見出しと添え書きに合うと確かめた写真だけ | ビフォーアフター訴求・笑顔訴求を構造的に拒否。「夜の儀式」の想像の余地で品位を保つ | 顔のアップ、施術中の笑顔、ビフォーアフター |
| 写真トーン | 暗背景、ランプ／蝋燭の人工光、低彩度、縦長 portrait | 自然光は「白い昼の美」になる。夜のメゾンは人工光でしか成立しない | 自然光・明るい背景・正方形クロップ |
| CTA トーン | 「ご予約」「お問合せ」「Réservation」のみ | 直接的な行動命令は俗。丁寧な招きの言葉で「来てもよろしいですか」のニュアンスを作る | 「予約する」「今すぐ」「無料相談」 |
| Hover 演出 | 真鍮の hairline が左から右へ伸びる + 文字色がアイボリーか真鍮へ。主ボタンは明るい真鍮が左から満ちる | 「灯が一筋ともる」感覚。装飾的拡大・影は禁 | スケール変化、ドロップシャドウ、色のフラッシュ |
| 営業時間 | 14:00–24:00（最終受付 22:00） | 「夜のメゾン」を文字情報として構造的に証明する。朝開店だと矛盾する | 10:00–20:00 等の一般的時間帯 |
| 職人紹介 | 顔写真なし、手・道具のマクロのみ | 個人崇拝でなくメゾン全体の格を売る思想。顔出しはサロン全般の様式に流される | 顔写真＋プロフィール＋SNS リンク |

---

## 5. Design System

```css
/* Palette（文字に使う色） */
--bg:        #0e0a08;   /* near-black, 温度のある黒。革・蝋燭の影 */
--bg-soft:   #181210;   /* セクション分割の地 */
--ink:       #ebe6da;   /* アイボリー, 見出しと文の要 */
--ink-mute:  #a89f91;   /* 本文・補足・メタ情報。地に対して 7:1 */
--brass:     #b8a47a;   /* 唯一の差し色（アンティーク真鍮）。地に対して 8:1 */
--brass-lit: #d8c69c;   /* 主ボタンに触れたときの灯り */

/* Palette（線だけに使う色） */
--brass-soft:#6a5e44;   /* hairline / 区切り線 */
--ash:       #3a3a3a;   /* 暗背景上の薄い区切り線 */

/* Typography */
--font-display: 'Playfair Display', 'Didot', 'Noto Serif JP', serif;
--font-serif-jp:'Noto Serif JP', serif;            /* 和文（Weight 500+） */
--font-body:    'Inter', 'Noto Serif JP', sans-serif;
--font-meta:    'Inter', 'Noto Serif JP', sans-serif;  /* 時刻・番号・小さな札 */

/* Scale */
--fs-hero:    clamp(56px, 9vw, 144px);   /* 840px 以下は clamp(40px, 13vw, 72px) */
--fs-h2:      clamp(32px, 4vw, 64px);
--fs-body:    16px;
--fs-cap:     12px;                      /* いちばん小さい文字 */
--lh-body:    1.9;                       /* 行間広め */
--lh-display: 1.15;
--tracking-display: 0.04em;
--tracking-eyebrow: 0.26em;              /* 小さな欧文の札。840px 以下は .12em */
--tracking-body:    0.02em;

/* Layout */
--max:        1280px;
--pad-x:      clamp(24px, 5vw, 80px);    /* 840px 以下は 1.25rem */
--head-h:     76px;                      /* 頭の帯。1024px 未満は 64px */
--gap-section:8rem;                      /* 節の間隔。840px 以下は 4.5rem */
--gap-head:   4.5rem;                    /* 見出しから中身まで。840px 以下は 2.5rem */
--gap-col:    clamp(2.4rem, 6vw, 5rem);
--split:      58%;                       /* 右の列の左端 */

/* Motion */
--ease:       cubic-bezier(.2,.7,.2,1);
--dur:        .8s;                       /* 入りのフェードイン */
--dur-hover:  .35s;

/* Borders */
--hairline:     1px solid var(--brass-soft);
--hairline-ash: 1px solid var(--ash);

/* Photo */
--photo:      grayscale(.2) sepia(.14) brightness(.9);
```

### セクション構成

```text
index.html
├── header.top              固定。透明→スクロール時に near-black へ（1024px 未満は near-black のまま）
├── section.hero            蝋燭の暗写真 + "Par la nuit." 短いコピー + 主ボタン + 灯の印
├── section.maison          LA MAISON — メゾンの哲学と建築素材
├── section.rituel          LE RITUEL — 来館から退館までの 4〜5 ステップ
├── section.soins           LES SOINS — ヘア／スパ／頭浸浴等の施術一覧
├── section.artisans        LES ARTISANS — 職人紹介（顔なし・手と道具）
├── section.heures          LES HEURES — 営業時間 14:00–24:00 と住所、予約の欄（#reservation）
└── footer                  "Par la nuit, la beauté."
```

### コピーサンプル

```text
[Hero]
Par la nuit.
夜のために、整える。
                                        — Maison d'Ombre

[Section eyebrow]
— LE RITUEL —     一夜の流れ

[CTA]
Réservation         ご予約
Contact             お問合せ

[Footer]
Par la nuit, la beauté.
夜によって、美は。
```

---

## ボタンと配置の決まり（2026-12）

| 項目 | 決まり |
|------|--------|
| ボタン | 標準は文字 16px・高さ 50px、小は 14px・46px の 2 つだけ。太さ 500、角丸 0。押すと 0.97 倍 |
| 主ボタン | 真鍮の塗りは、最初の画面の「Réservation　ご予約」1 つだけ。360×740 でも最初の画面に入る |
| 押す場所 | 文の途中でないリンクは高さ 44px 以上。メニューの行は 66px、予約の欄の行は 50px |
| 頭の帯 | 高さ 76px。1024px 未満は 64px で、店名と「メニュー」の 1 行 |
| メニュー | 横並びと同じ一覧を `popover` で開く。地と同じ黒で塗り切った幕に、行き先が 0.05 秒ずつ遅れて浮かぶ（1 行 0.35 秒） |
| 節の間隔 | 節の上下は 8rem、840px 以下は 4.5rem。見出しと中身の間は 4.5rem と 2.5rem |
| 左端 | 見出し・写真・一覧は `--pad-x` の 1 本。右の列（添え文・本文・表・連絡先）は `--split`（58%）の 1 本 |
| 文字の色 | 見出しと要 `--ink`、本文と補足 `--ink-mute`、差し色 `--brass`。`--brass-soft`・`--ash` は線だけ |
| 文字の大きさ | 12px を割らない。和文の本文は 15〜16px。欧文の札は、狭い画面で字間だけを詰める |
| 折り返し | 和文は `word-break: keep-all` と `<wbr>`。句読点と語の切れ目だけで折る |
| 蝋燭の写真 | 燭台が、営業時間の上の線に立つ。写真の黒は `mix-blend-mode: screen` で地に溶かす。640px 以下は文の幅を 14em に絞り、右に並べる |
| この店の動き | 「蝋燭、点いております」の灯。4 秒で吸って 4 秒で吐き、外の輪が 0.25 秒と 0.5 秒遅れてつく。押すと止まり、もう一度押すと続きから（手本：UI Moments の Breath Orb） |

---

## 6. References

### 参照サイト
- [Aman Spa](https://www.aman.com/spa) — 暗背景 × serif × 過剰な余白の品格、CTA は "Discover" / "Explore" の招きの言葉。「装飾の少なさで luxury を成立させる」設計思想
- [uka](https://uka.co.jp/) — 番号付きセクション（01/03 等）の品位、詩的な日本語コピーのトーン（「うれしくって、うつくしいほうへ」のような lyrical な声）
- [PEEK-A-BOO](https://www.peek-a-boo.co.jp/) — 1977 年創業の heritage 訴求、職人哲学（「日々葛藤し精進しながら」）を前面に出す restraint の設計
- [Le Labo](https://www.lelabo.com/) — アポセカリ（薬種商）の道具感、フランス語＋英語の囁き、minimalist craft のトーン
- [Sisley Paris](https://www.sisley-paris.com/) — French house の格と落ち着いた声色

### Google Fonts
- [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) — display serif（高コントラスト、メゾン媒体由来）
- [Noto Serif JP](https://fonts.google.com/noto/specimen/Noto+Serif+JP) — 和文明朝（Weight 500 以上を使用）
- [Inter](https://fonts.google.com/specimen/Inter) — 補助 sans（メタ情報・営業時間・住所のみ）

### 写真（Unsplash）
| 場所 | 写っているもの | id |
|------|----------------|----|
| 最初の画面 | 燭台に立つ一本の蝋燭 | `photo-1640085461451-e3dc47415dd1` |
| La Maison | 円い吊り灯のともる夜の広間 | `photo-1678686425633-84fc103e2727` |
| Le Coiffeur | 櫛と鋏を持って重ねた両手 | `photo-1624981014681-47c20b7bb67b` |
| L'Apothicaire | 縁だけが光る三本のガラス瓶 | `photo-1681937425985-e6766b090115` |
| La Masseuse | 暗がりで触れ合う両手 | `photo-1654876691678-5e49800246cc` |

### 内部参照
- [PLAN_BEAUTY_SALON.md](../../PLAN_BEAUTY_SALON.md) — シリーズ上位計画（高級感の出し方 10 項目、写真戦略、動き方針）
- [stationery/mono/spec.md](../../stationery/mono/spec.md) — spec フォーマットの基準
- [fitness-gym/salon/spec.md](../../fitness-gym/salon/spec.md) — 暗色系トーン × serif の参考（ホテルラウンジ軸の高級感）
