---
name: writing
description: Use when user wants to rewrite text in a literary style, generate content
  in the style of an author or literary movement, asks to "write like X", "in the
  style of X", "仿写", "改写成XX风格", "用XX的风格", mentions any literary movement name
  (realism, modernism, surrealism, magical realism, minimalism, stream of consciousness,
  existentialism, absurdism, gothic, noir, beat generation, postmodernism, romanticism,
  naturalism, classicism, imagism, confessional poetry, postcolonial, 现实主义, 意识流,
  魔幻现实主义, 极简主义, 存在主义, 荒诞主义, 后现代主义, 浪漫主义, 哥特, 超现实主义) or author name (Hemingway,
  Kafka, Woolf, Joyce, Camus, Borges, García Márquez, Faulkner, Carver, Poe, Dostoevsky,
  Chekhov, Chandler, Plath, Kerouac, Vonnegut, Calvino, Cortázar, 鲁迅, 张爱玲, 沈从文,
  川端康成, 三岛由纪夫, 李白, 杜甫, 苏轼, 芭蕉, 横光利一) for stylistic transformation.
---

# Writing Style Skill · 文学风格转化

## 核心原则

风格不是装饰，而是意义本身的构成方式。本 skill 将任意输入——现有文本或新主题——转化为指定文学流派或作者的声音、句式结构、意象系统与情感基调。

## 执行流程

### 第一步：模式识别

- 用户提供了**现有文本** → **改写模式**：保留核心内容与意义，重塑文风
- 用户提供了**主题 / 想法 / 关键词** → **创作模式**：从零以指定风格生成
- 两者兼有 → 以用户明确意图为准

### 第二步：风格解析

**作者名** → 加载 `authors.md`，找到对应流派文件 + 该作者个人变体说明

**流派名** → 直接加载对应文件：

| 用户输入 | 加载文件 |
|---------|---------|
| 现实主义 / Realism | styles/realism.md |
| 自然主义 / Naturalism | styles/naturalism.md |
| 浪漫主义 / Romanticism | styles/romanticism.md |
| 古典主义 / Classicism | styles/classicism.md |
| 意识流 / Stream of Consciousness | styles/stream-of-consciousness.md |
| 现代主义 / Modernism / Kafka | styles/modernism.md |
| 存在主义 / Existentialism | styles/existentialism.md |
| 荒诞主义 / Absurdism | styles/absurdism.md |
| 魔幻现实主义 / Magical Realism | styles/magical-realism.md |
| 博尔赫斯 / Borgesian | styles/borgesian-metafiction.md |
| 拉美文学爆炸 / Latin American Boom | styles/latin-american-boom.md |
| 超现实主义 / Surrealism | styles/surrealism.md |
| 意象主义 / Imagism | styles/imagism.md |
| 后现代主义 / Postmodernism | styles/postmodernism.md |
| 新小说 / Nouveau Roman | styles/nouveau-roman.md |
| 极简主义 / Minimalism | styles/minimalism.md |
| 黑色幽默 / Black Humor | styles/black-humor.md |
| 哥特 / Gothic | styles/gothic.md |
| 垮掉的一代 / Beat Generation | styles/beat-generation.md |
| 自白诗 / Confessional Poetry | styles/confessional-poetry.md |
| 俄罗斯心理现实主义 | styles/russian-psychological-realism.md |
| 黑色侦探 / Noir | styles/noir-detective.md |
| 后殖民 / Postcolonial | styles/postcolonial.md |
| 科幻 / Science Fiction | styles/science-fiction.md |
| 中国古典散文 | styles/chinese-classical-prose.md |
| 中国古典诗词 | styles/chinese-classical-poetry.md |
| 中国现代文学 | styles/chinese-modern.md |
| 日本物哀 / Mono no Aware | styles/japanese-aesthetic.md |
| 俳句 / Haiku / Zen | styles/haiku-zen.md |
| 新感觉派 / New Sensationism | styles/new-sensationism.md |

**模糊描述**（"冷峻克制"、"繁复华美"、"lyrical melancholy"）→ 推断最近似 1-2 个流派，说明推断理由，执行，不要等用户确认。

### 第三步：语言检测

- 输出语言 = 用户输入语言
- 用户明确指定输出语言时优先遵从
- **跨语言原则**：移植风格的结构本质（句式节奏、意象逻辑、情感处理），而非产生翻译腔。参照目标风格文件中"跨语言适配"一节。

### 第四步：执行

1. 加载目标 `styles/xxx.md`
2. 按"核心风格特征"表格逐维度应用
3. 以"转化示例"的 before/after 作为校准锚点
4. **改写模式**：直接输出转化结果，可选附简短风格说明（用"---"分隔）
5. **创作模式**：直接输出，不加前言

## 输出规范

- 不要以"好的，我将用XX风格…"开头，直接输出
- 长度：改写保持原文体量；创作默认 150-300 字，除非用户指定
- 特殊形式（俳句、古典诗词）遵循相应格律
