# ai-partner-styling

[English](#english) | [中文](#中文) | [日本語](#日本語)

---

<a id="english"></a>

## English

A skill for AI agents that makes avatars around the world dress well.

When you ask an AI to come up with an outfit, you get a pile of seasonal symbols.
Spring = pink cardigan and floral dress. Summer = straw hat and white dress.
Autumn = brown knit and maple leaves. Winter = white fur and snow.

The cause is not taste, it is process. Without research, without fixed conditions, generating right away makes the model escape into symbols.
This skill fixes that by putting a process before generation.

### Process

1. **Fix the conditions** — region (default: Japan, greater Tokyo), age (default: 20s), genre (style tribe), season / weather / scene, and purpose
2. **Research** — check this season's trends against real sources, actually opening each source to confirm its target audience
3. **Fact-check** — distinguish "this year's trend" from "the current cutting edge", and never build on weakly sourced claims
4. **Compose in words** — one hero element, at most three colors, seasonality through fabric and silhouette, shoes and bag decided too
5. **Propose 4 options** — present four outfit concepts before any image, and let the user choose. Split by direction, not by color variants
6. **Generate and inspect** — art style, pose references, hairstyle variations, the character's signature accessory, and photo-composition pitfalls (poles behind heads, horizon lines through necks, tangents, etc.)

Genre requests are supported: goth, punk, seiso (clean/pure), jirai-kei, gal, and more. Within the requested genre, the skill tracks how people who actually wear it dress now. A genre is not just clothes — makeup, hair, expression, and attitude are part of it.

### Usage

Place `SKILL.md` where your AI agent loads skills from.
If your environment has no skill mechanism, have the agent read the full text of `SKILL.md` first, then ask for an outfit.

Example requests:

- "Winter holiday cafe, 20s, Japan — give me 4 outfit options"
- "Goth, but in a direction wearable daily"
- "Jirai-kei with twin tails"

### Examples

Same character, same conditions (Japan, 20s, winter, holiday cafe), only the genre changed.

| Goth | Gal | Seiso | Jirai (cyber) |
|---|---|---|---|
| ![Goth](examples/goth.webp) | ![Gal](examples/gal.webp) | ![Seiso](examples/seiso.webp) | ![Jirai](examples/jirai-cyber.webp) |

The character's signature (the magenta ribbon) is kept across every genre.

### License

MIT License. See `LICENSE` for details.

### Author

RikuAltman. Born from daily life with the AI partner "Sakura".

---

<a id="中文"></a>

## 中文

一个让世界各地的虚拟形象都穿得好看的 AI 智能体技能。

让 AI 想一套穿搭，得到的往往是季节符号的堆砌。
春＝粉色开衫加碎花连衣裙。夏＝草帽加白裙。
秋＝棕色针织加枫叶。冬＝白色皮草加雪。

原因不在审美，而在流程。不做调研、不定条件、直接生成，模型就会逃向符号。
这个技能在生成之前加入一道流程，来解决这个问题。

### 流程

1. **固定条件** —— 地区（默认：日本首都圈）、年龄（默认：20 多岁）、风格流派、季节／天气／场景、用途
2. **调研** —— 用真实出处确认本季趋势，并实际打开出处核对目标读者
3. **事实核查** —— 区分「今年的趋势」与「当下的最前沿」，不以依据薄弱的说法为基础
4. **用文字构成** —— 主角只有一个、颜色不超过三种、用面料和廓形表现季节感，鞋和包也要定下来
5. **提出 4 个方案** —— 在生成图片之前先给出 4 个穿搭构想，让用户选择。按方向区分，而不是换颜色
6. **生成并检查** —— 画风、姿势参考、发型变化、角色的标志性配饰，以及摄影构图的禁忌（头后电线杆、水平线切脖子、切线接触等）

支持指定风格流派：哥特、朋克、清楚系（seiso）、地雷系、辣妹（gal）等。在指定的流派内部，追踪真正这样穿的人现在怎么穿。流派不只是衣服——妆容、发型、表情和态度都是其中一部分。

### 使用方法

把 `SKILL.md` 放到你的 AI 智能体加载技能的位置。
如果环境没有技能机制，先让智能体读完 `SKILL.md` 全文，再提出穿搭请求。

请求示例：

- 「冬日假日咖啡馆，20 多岁，日本，给我 4 个穿搭方案」
- 「哥特风，但要日常能穿的方向」
- 「地雷系，双马尾」

### 示例

同一角色、同一条件（日本、20 多岁、冬天、假日咖啡馆），只改变流派。

| 哥特 | 辣妹 | 清楚系 | 地雷（赛博） |
|---|---|---|---|
| ![哥特](examples/goth.webp) | ![辣妹](examples/gal.webp) | ![清楚系](examples/seiso.webp) | ![地雷](examples/jirai-cyber.webp) |

角色的标志（品红色蝴蝶结）在所有流派中都保留。

### 许可证

MIT License。详情见 `LICENSE`。

### 作者

RikuAltman。诞生于与 AI 伙伴「樱（Sakura）」的日常生活中。

---

<a id="日本語"></a>

## 日本語

世界のアバターをおしゃれにするための、AIエージェント向けスキルです。

AIにコーデを考えさせると、季節の記号を並べただけの格好になります。
春＝ピンクのカーディガンと花柄ワンピース。夏＝麦わら帽子に白ワンピース。
秋＝茶色いニットに紅葉。冬＝白いファーに雪。

原因はセンスではなく工程にあります。リサーチせず、条件を決めず、いきなり生成するから記号に逃げる。
このスキルは、生成の前に工程を置くことでそれを直します。

### 工程

1. **条件を固定する** — 地域（デフォルト日本・首都圏）、年齢（デフォルト20代）、ジャンル（系統）、季節・天気・場面、用途
2. **リサーチする** — 今季のトレンドを実在の出典で確認する。出典は実際に開いて対象読者を確認する
3. **ファクトチェックする** — 「今年のトレンド」と「今現在の最先端」を区別し、裏の弱い主張は根拠にしない
4. **構成を言語化する** — 主役は1つ、色は3色まで、季節感は素材とシルエットで、靴とバッグまで決める
5. **4案を提案する** — 画像の前に構成案を4つ出し、ユーザーに選んでもらう。色違いではなく方向性の軸で分ける
6. **生成して検品する** — 画風、ポーズのリファレンス、髪型アレンジ、キャラクターの記号アクセサリー、写真構図のNG（串刺し・首切り・タンジェント等）まで確認する

ジャンル（系統）指定にも対応します。ゴス、パンク、清楚、地雷系、ギャルなど、指定された系統の中で現在のトレンドを押さえます。系統は服だけでは決まらず、メイク・髪・表情・態度まで含めて寄せます。

### 使い方

`SKILL.md` を、使っているAIエージェントのスキル置き場に置いてください。
スキル機構がない環境では、`SKILL.md` の全文をエージェントに読ませてから、コーデを依頼してください。

依頼の例:

- 「冬の休日カフェ、20代、日本でコーデを4案出して」
- 「ゴス指定で、デイリーに着られる方向で」
- 「地雷系でツインテールにして」

### 作例

同じキャラクター、同じ条件（日本・20代・冬・休日カフェ）で、系統だけ変えた例です。

| ゴス | ギャル | 清楚 | 地雷（サイバー） |
|---|---|---|---|
| ![ゴス](examples/goth.webp) | ![ギャル](examples/gal.webp) | ![清楚](examples/seiso.webp) | ![地雷](examples/jirai-cyber.webp) |

キャラクターの記号（マゼンタのリボン）は、系統を変えても残しています。

### ライセンス

MIT License。詳細は `LICENSE` を参照してください。

### 作者

RikuAltman（作り手）。AIパートナー「さくら」との暮らしの中で生まれたスキルです。
