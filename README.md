# ✍️ Writing Style Skill · 文学风格转化技能包

> A comprehensive Claude Code skill for transforming any text or prompt into one of **30 global literary styles** — or the voice of **80+ named authors** — across languages.

[English](#english) · [中文](#中文)

---

## English

### What Is This?

This is a [Claude Code](https://claude.ai/claude-code) skill that turns any input into a chosen literary style. Give it existing text to rewrite, or a topic to write from scratch. It knows 30 major literary movements from around the world and over 80 named authors.

### Quick Start

**Install:**
```bash
# Clone into your Claude skills directory
git clone https://github.com/JulyanXu/writing-skill.git ~/.claude/skills/writing
```

**Use in any Claude Code session:**
```
用鲁迅的风格改写这段话：[your text]
Rewrite this in Hemingway's style: [your text]
用魔幻现实主义风格写一个关于城市孤独的故事
Write about loss in the style of Woolf's stream of consciousness
```

### The 30 Literary Movements

| # | Movement | Key Authors | Signature |
|---|----------|-------------|-----------|
| 1 | **Realism** 现实主义 | Tolstoy, Flaubert, Balzac, Dickens | Precise social detail, deep psychological motivation |
| 2 | **Naturalism** 自然主义 | Zola, Dreiser | Determinism, environment as fate, biological drives |
| 3 | **Romanticism** 浪漫主义 | Hugo, Keats, Byron, Shelley | Emotion supreme, nature worship, heroic tragedy |
| 4 | **Classicism** 古典主义 | Pope, Racine, Dryden | Reason, symmetry, moral instruction |
| 5 | **Stream of Consciousness** 意识流 | Woolf, Joyce, Faulkner | Interior monologue, fractured time, sensory association |
| 6 | **Modernism** 现代主义 | Kafka, Eliot | Alienation, fragmented narrative, dense symbolism |
| 7 | **Existentialism** 存在主义 | Camus, Sartre | Flat affect, absurd confrontation, radical freedom |
| 8 | **Absurdism** 荒诞主义 | Beckett, Ionesco | Language loops, suspended meaning, cold comedy |
| 9 | **Magical Realism** 魔幻现实主义 | García Márquez, Allende | Magic as fact, myth meets everyday, generational time |
| 10 | **Borgesian Metafiction** 博尔赫斯元小说 | Borges | Labyrinths, infinite mirrors, fictional encyclopedias |
| 11 | **Latin American Boom** 拉美文学爆炸 | Cortázar, Vargas Llosa, Fuentes | Multiple timelines, political allegory, formal experiment |
| 12 | **Surrealism** 超现实主义 | Breton, Lorca | Dream logic, automatic writing, impossible images |
| 13 | **Imagism** 意象主义 | Pound, H.D. | Single precise image, zero ornamentation, direct sensation |
| 14 | **Postmodernism** 后现代主义 | Pynchon, Calvino, DeLillo | Self-referential, pastiche, narrative labyrinths |
| 15 | **Nouveau Roman** 新小说 | Robbe-Grillet, Sarraute | Camera-eye objectivity, dissolved character, rejected plot |
| 16 | **Minimalism** 极简主义 | Hemingway, Carver | Iceberg principle, omission, dialogue-as-weight |
| 17 | **Black Humor** 黑色幽默 | Vonnegut, Heller | Tragedy played for laughs, irony accelerated |
| 18 | **Gothic** 哥特文学 | Poe, Lovecraft, Shelley | Dread atmosphere, decay, the uncanny |
| 19 | **Beat Generation** 垮掉的一代 | Kerouac, Ginsberg | Spontaneous prose, jazz rhythm, the open road |
| 20 | **Confessional Poetry** 自白诗 | Plath, Sexton | Raw autobiography, body as text, no decorum |
| 21 | **Russian Psychological Realism** 俄罗斯心理现实主义 | Dostoevsky, Chekhov | Soul-interrogation, suffering as revelation |
| 22 | **Noir / Hard-Boiled** 黑色侦探 | Chandler, Hammett | City shadows, cynical narrator, moral ambiguity |
| 23 | **Postcolonial** 后殖民文学 | Achebe, Rushdie, Coetzee | Identity fracture, language as power, oral meets written |
| 24 | **Science Fiction** 科幻文学 | Philip K. Dick, Le Guin | Thought experiment, estrangement, technology as mirror |
| 25 | **Classical Chinese Prose** 中国古典散文 | 韩愈, 苏轼, 柳宗元 | Rhythmic balance, Confucian moral gravity,气韵 |
| 26 | **Classical Chinese Poetry** 中国古典诗词 | 李白, 杜甫, 李清照, 辛弃疾 | Condensed imagery, tonal music, meaning in white space |
| 27 | **Chinese Modern Literature** 中国现代文学 | 鲁迅, 张爱玲, 沈从文 | Enlightenment irony / desolate worldliness / pastoral purity |
| 28 | **Japanese Mono no Aware** 日本物哀美学 | 川端康成, 三岛由纪夫 | Transience as beauty, sensory precision, unspoken grief |
| 29 | **Haiku / Zen Aesthetic** 俳句禅意 | 芭蕉, 蕪村 | The eternal instant, seasonal anchor, silence as meaning |
| 30 | **New Sensationism** 新感觉派 | 横光利一, 早期川端 | Urban speed, sensory montage, subjective immediacy |

### How It Works

The skill has three components:

```
SKILL.md          — Entry point: mode detection, style routing, language detection
authors.md        — 80+ author → style file mappings
styles/           — 30 style files, each containing:
  ├── Historical context
  ├── 7-dimension style feature table
  ├── Representative authors with personal variants
  ├── Original style example (authentic passage)
  ├── Transformation example (same base sentence → 30 different outputs)
  └── Application tips for Claude (rewrite / generate / cross-language)
```

**Three routing modes:**
1. **Author name** → looks up `authors.md`, loads the style file + personal variant
2. **Movement name** → loads the matching `styles/xxx.md` directly
3. **Vague description** ("cold and restrained", "lush and melancholic") → infers closest 1-2 styles and proceeds

**Language handling:** Output always matches the user's input language. Cross-language style adaptation preserves the structural essence (sentence rhythm, imagery logic, emotional register) — not a translation feel.

### Usage Examples

```
# Rewrite mode — transform existing text
用卡夫卡的风格改写这段话：老板叫他去会议室，他点了点头走过去。

# Generation mode — create from scratch
以魔幻现实主义风格，写一段关于上海老弄堂的文字

# Author-specific
Write a paragraph about Monday morning in Carver's style

# Cross-language
用英文写，但是用鲁迅的风格，主题是现代人的孤独

# Classical forms
以李白的风格写一首关于月亮的诗

# Haiku
Write a haiku about waiting in the rain
```

### The Transformation Benchmark

Every style file transforms the same base sentence, letting you see all 30 styles side by side:

> **Input:** 他走进咖啡馆，点了一杯咖啡，坐下来等她。
> *(He walked into the café, ordered a coffee, and sat down to wait for her.)*

| Style | Output |
|-------|--------|
| **Minimalism** | 他走进咖啡馆。"一杯咖啡。"服务员走了。他找了靠窗的位子坐下。外面在下雨。他等着。 |
| **Stream of Consciousness** | 咖啡的气味，焦苦的，让他想起——不，别想——她今天会来吗，窗外一辆公共汽车轰隆驶过…… |
| **Magical Realism** | 那天他走进咖啡馆已经是第十七年了。咖啡端上来的时候还冒着热气，仿佛从未冷却过。 |
| **Existentialism** | 他走进了咖啡馆。他要了一杯咖啡。他坐下来等她。这三个动作本身没有任何意义，但他仍然做了。 |
| **Borgesian** | 在《等待百科全书》（苏黎世，1934年，迄今仍属伪书）的第七卷中，记录了这个男人走进咖啡馆的三百四十七种变体…… |
| **鲁迅** | 他踅进那间咖啡馆，照例叫了一杯咖啡——这也是他唯一还会的事了——等着。等她来，等她不来，都是一样的。 |
| **张爱玲** | 咖啡馆里浮着一种暗黄的光，像旧照片的颜色。他坐在那里，手边是一杯冷却中的咖啡，想着她可能不会来。这念头像针一样，细小，却是真的疼。 |
| **Haiku** | 冬雨中——/空杯渐凉/无人来 |
| **New Sensationism** | 门。光。热气扑面——咖啡的苦香，瞬间嵌入肺腔。他坐下。椅子对面，空。她的不在，比她的在更响亮。 |

*See all 30 transformations inside each `styles/` file.*

### File Structure

```
~/.claude/skills/writing/
├── README.md
├── SKILL.md                              ← Claude entry point
├── authors.md                            ← 80+ author index
└── styles/
    ├── absurdism.md
    ├── beat-generation.md
    ├── black-humor.md
    ├── borgesian-metafiction.md
    ├── chinese-classical-poetry.md
    ├── chinese-classical-prose.md
    ├── chinese-modern.md
    ├── classicism.md
    ├── confessional-poetry.md
    ├── existentialism.md
    ├── gothic.md
    ├── haiku-zen.md
    ├── imagism.md
    ├── japanese-aesthetic.md
    ├── latin-american-boom.md
    ├── magical-realism.md
    ├── minimalism.md
    ├── modernism.md
    ├── naturalism.md
    ├── new-sensationism.md
    ├── noir-detective.md
    ├── nouveau-roman.md
    ├── postcolonial.md
    ├── postmodernism.md
    ├── realism.md
    ├── romanticism.md
    ├── russian-psychological-realism.md
    ├── science-fiction.md
    ├── stream-of-consciousness.md
    └── surrealism.md
```

### Adding New Styles

Each style file follows this template:

```markdown
# 流派名 · Movement Name

## 历史定位
[2-3 sentences: historical context, emergence, influence]

## 核心风格特征
| 维度 | 特征描述 |
|------|----------|
| 句式结构 | ... |
| 叙事视角 | ... |
| 时间处理 | ... |
| 意象密度 | ... |
| 情感处理 | ... |
| 词汇倾向 | ... |
| 禁用元素 | ... |

## 代表作家与各自变体
- **Author A**: personal style variant
- **Author B**: personal style variant

## 原文风格示例
> [Authentic passage, 50-150 words, with source]

## 转化示例
**输入：** 他走进咖啡馆，点了一杯咖啡，坐下来等她。
**输出：** [transformed version]

## 应用提示
- 改写时优先调整：...
- 生成时注意：...
- 跨语言适配：...
```

To add a new author, append a row to `authors.md` pointing to the nearest style file.

---

## 中文

### 这是什么？

这是一个 [Claude Code](https://claude.ai/claude-code) 技能包，能将任意输入转化为指定文学风格。可以改写现有文本，也可以从主题直接创作。覆盖全球 **30 个主要文学流派**、**80+ 位代表作家**，支持跨语言风格适配。

### 安装

```bash
git clone https://github.com/JulyanXu/writing-skill.git ~/.claude/skills/writing
```

### 使用方式

```
# 改写模式
用海明威的风格改写这段话：[你的文字]

# 创作模式
以魔幻现实主义风格写一段关于老城区的故事

# 指定作者
用张爱玲的风格描写一场告别

# 古典形式
以李白的风格写一首关于月亮的诗

# 跨语言
用英文写，但是用鲁迅的风格
```

### 设计理念

每个风格文件包含：
- **历史定位**：该流派的时代背景与影响范围
- **核心风格特征表**：句式结构、叙事视角、时间处理、意象密度、情感处理、词汇倾向、禁用元素七个维度
- **代表作家变体**：每位作家在流派内的个人偏移
- **原文示例**：精选该流派标志性段落
- **转化示例**：同一基准句的风格转化对比
- **应用提示**：直接写给 Claude 的执行指令锚点

### 基准句转化对比

所有 30 个风格文件均对同一输入句进行转化：

> **输入**：他走进咖啡馆，点了一杯咖啡，坐下来等她。

这样可以横向比较 30 种风格的转化差异，也帮助 Claude 校准转化幅度。

---

## Contributing

PRs welcome for:
- New literary movements or regional traditions
- Additional authors in `authors.md`
- Improved transformation examples
- Translations of the documentation

---

## License

MIT — use freely, attribute kindly.

---

*Built with [Claude Code](https://claude.ai/claude-code) · Skill format by [Superpowers](https://github.com/superpowers)*
