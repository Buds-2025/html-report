# 内容拆解方法论

当用户提供原始内容（文章、笔记、报告、想法）时，必须先将其拆解为结构化数据，再映射到模板的对应模块。本文件定义拆解的步骤、判断标准、和输出格式。

## 拆解总流程

```
原始内容
  ↓
步骤 1: 内容性质判断
  ↓
步骤 2: 提取核心信息（标题、观点、数据、人物、引言）
  ↓
步骤 3: 推断结构骨架（章节 / 时间线 / 对比 / 指标）
  ↓
步骤 4: 选择风格模板
  ↓
步骤 5: 替换占位内容，生成最终 HTML
```

## 步骤 1：内容性质判断

读取用户内容，回答以下问题：

| 问题 | 选项 |
|------|------|
| 内容类型是什么？ | 技术分析 / 文化评论 / 教程科普 / 产品介绍 / 个人观点 / 行业事件 / 读书笔记 / 旅行日志 |
| 字数大概多少？ | 短文（<500） / 中等（500-2000） / 长文（>2000） |
| 有明确的数字 / 数据吗？ | 有 / 部分 / 无 |
| 有时间维度吗？ | 有（历程、年表） / 无 |
| 有对比关系吗？ | 有（多个对象） / 无 |
| 情感基调？ | 严肃 / 轻松 / 激情 / 克制 / 戏谑 |
| 目标读者？ | 工程师 / 设计师 / 大众 / 决策者 / 学生 |

**根据回答初步过滤风格**：

- 严肃 + 工程师 → tech
- 严肃 + 知识 → japanese-magazine
- 激情 + 创意 → dazzle
- 轻松 + 年轻 → anime
- 创意 + 复古 → memphis
- 戏谑 + 观点 → neo-brutalism

## 步骤 2：提取核心信息

无论风格如何，从内容中提取以下字段：

### 必填字段

```yaml
title: "主标题（10-20 字）"
subtitle: "副标题（20-40 字）"
summary: "300 字以内的内容概述"
hero_text: "Hero 区展示的核心金句（1-2 句）"
```

### 数据字段（可选）

```yaml
metrics:  # 4 项关键指标
  - label: "标签"
    value: "数值"
    unit: "单位"
    note: "说明"
key_facts:
  - fact: "事实描述"
    context: "背景说明"
```

### 章节字段（可选）

```yaml
sections:
  - heading: "章节标题"
    subheading: "副标题"
    body: "正文段落"
    type: "narrative | list | comparison | quote"
```

### 时间线字段（可选）

```yaml
timeline:
  - year: "2021"
    title: "事件标题"
    description: "事件描述"
    phase: "DEBUT | GROWTH | EXPAND | MATURE"
```

### 对比字段（可选）

```yaml
comparisons:
  - dimension: "维度名称"
    items:
      - name: "对象 A"
        description: "特点"
      - name: "对象 B"
        description: "特点"
```

### 引言字段（可选）

```yaml
quotes:
  - text: "金句内容"
    attribution: "出处（人名 / 书名）"
```

### 结语字段（必填）

```yaml
conclusion: "总结性段落（100-200 字）"
signoff: "落款（作者、来源、日期）"
```

## 步骤 3：推断结构骨架

根据提取的信息，按以下优先级生成模块：

1. **必出模块**（任何内容都包含）
   - Hero（标题 + 副标题）
   - Manifesto（核心观点 1 段）
   - Metrics（如果有任何数字）
   - Conclusion（总结）

2. **按内容类型出**
   - **技术分析** → 三列特性 + 时间线
   - **文化评论** → 引言 + 三视角 + 结语
   - **教程科普** → 步骤列表 + 代码示例
   - **产品介绍** → 4 项指标 + 特性对比
   - **个人观点** → 引言 + 论证 + 结论
   - **行业事件** → 时间线 + 关键人物

3. **可选模块**（视内容）
   - Pullquote（如果有金句）
   - 人物卡片（如果有主角）
   - 数据可视化（如果有大量数字）
   - 推荐阅读（如果有引用）

## 步骤 4：风格选择

参考 `style-analysis.md` 的决策树。如果用户没有指定：

- **默认推荐**：japanese-magazine（最通用、最安全）
- **次选**：tech（如果内容偏技术）

如果用户指定了，明确使用指定风格，不要二次询问。

## 步骤 5：生成 HTML

### 替换规则

读取 `assets/templates/` 中对应模板，做以下替换：

| 占位 | 替换为 |
|------|--------|
| `<title>` 标签 | 用户标题 |
| Hero h1 / h2 | 主标题 |
| Hero sub | 副标题 |
| Hero deck | 概述段落 |
| Manifesto 段落 | 核心观点 |
| 4 个 metric cards | 用户数据 |
| 3 列 pillars | 用户对比维度 |
| 时间线 events | 用户事件 |
| Quote | 用户引言 |
| Conclusion | 用户结语 |
| Footer 元数据 | 用户信息 |

### 内容长度建议

| 模板 | Hero 标题 | Hero sub | Manifesto | 每个 section | Conclusion |
|------|-----------|----------|-----------|--------------|------------|
| 日式杂志 | < 12 字 | 30-60 字 | 80-150 字 | 100-200 字 | 80-150 字 |
| 动漫 | < 15 字 | 20-50 字 | 60-120 字 | 80-150 字 | 60-120 字 |
| 科技 | < 25 字 | 40-80 字 | 100-180 字 | 80-150 字 | 100-180 字 |
| 炫酷 | < 20 字 | 30-60 字 | 60-100 字 | 60-120 字 | 60-100 字 |
| 孟菲斯 | < 12 字 | 30-50 字 | 80-140 字 | 80-150 字 | 80-150 字 |
| 新丑 | < 15 字 | 30-60 字 | 60-120 字 | 80-150 字 | 80-150 字 |

### 不要做的事

- **不要瞎编数据**：如果用户没提供数字，省略 metrics 块或留空
- **不要强行分章节**：如果用户内容很简短，保留 1-2 章节即可
- **不要重复内容**：每个 section 应有独立信息
- **不要堆砌套话**：结语直接说结论，不重复 Hero 内容
- **不要换风格**：用户指定 A 就用 A，不要中途切到 B

## 内容拆解示例

### 输入

```
Astro 是个新的前端框架，5.0 刚发布。它用了 Islands Architecture，
默认 0KB JS，Lighthouse 跑分 100。是从 1.0 开始的，
2023 年 2.0 加了 Content Collections，2024 年 4.0 加了 Astro DB，
2025 年 5.0 加了 Actions。Fred Schott 说"Web 的本质是文档"。
我觉得这是个很好的框架，简单、轻量、回归 Web 本质。
```

### 拆解结果

```yaml
title: "Astro, and the Quiet Web"
subtitle: "第一章　静的・動的、その先へ"
summary: "かつて Web のフロントエンドは、JavaScript の饗宴であった。今日、Islands Architecture という思想が、その宴を終わらせようとしている。"
hero_text: "Web の本質は、文書である。"

metrics:
  - {label: "JS · DEFAULT", value: "0", unit: "KB", note: "新規 Astro ページの初期 JS ペイロード"}
  - {label: "LIGHTHOUSE", value: "100", unit: "/100", note: "実運用 200 サイトの中央値"}
  - {label: "TTI · ISLANDS", value: "0.3", unit: "sec", note: "hydration 完了までの時間"}

pillars:
  - {dimension: "Design", desc: "HTML-first、Zero JS、Islands hydration"}
  - {dimension: "Developer", desc: ".astro、Content Collections、Type-safe"}
  - {dimension: "Ecosystem", desc: "React/Vue/Svelte 対応、Multi-runtime"}

timeline:
  - {year: "2021", title: "Astro 1.0", desc: "初の安定版。Island Architecture が正式名称に。", phase: "DEBUT"}
  - {year: "2023", title: "Content Collections", desc: "型付きコンテンツ管理。", phase: "GROWTH"}
  - {year: "2024", title: "Astro DB", desc: "LibSQL ベースの組み込み DB。", phase: "EXPAND"}
  - {year: "2025", title: "v5.0 — Actions", desc: "フォーム宣言的に。", phase: "MATURE"}

quotes:
  - {text: "Web の本質は、文書である。", attribution: "Fred K. Schott"}

conclusion: "Astro は、決して派手な道具ではない。それは、飾り気を捨て、文書としての Web を取り戻そうとする、控えめで誠実な道具である。"
```

## 边缘情况

### 用户只输入一个标题

如果只给了标题，生成一个**单页** Hero 风格的极简报告。3-5 个 section 占位，用同义改写补充。

### 用户输入特别长

>5000 字时：
- 截取核心 30% 内容
- 优先保留：标题、关键数据、引言、结论
- 删去：重复论证、过渡段落

### 用户输入是纯数据（无文字）

聚焦 metrics 块，简化其他模块为 1 段说明。

### 用户输入是 URL / 引用

抓取页面核心信息（标题、首段、关键列表），按上面流程拆解。

### 用户没指定风格且内容模糊

提供 2-3 个候选风格让用户选，**不要自动选**。如果用户没空选，**默认 japanese-magazine**（最安全）。
