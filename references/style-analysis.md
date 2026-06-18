# 风格模板参考手册

本文件记录 `assets/templates/` 中 6 套预置模板的视觉特征、适用场景、技术要点。生成报告时，先读本文档确定风格选择，再读取对应模板。

## 1. 日式杂志风（japanese-magazine）

**对应文件**：`assets/templates/01-japanese-magazine.html`

### 视觉特征
- 字体：Shippori Mincho（衬线）+ Noto Sans JP（无衬线）+ JetBrains Mono（数字）
- 配色：纸色 `#f4f1ea` / 墨色 `#1a1a1a` / 朱红 `#c44536`（仅做口音）
- 版式：1180px 单栏 + 网格留白；标题用大号衬线，正文用无衬线
- 章节标识：横线 + 编号 + 日文小标 + 英文长标
- 图片：占位方块 + 编号 + "FIG.XX" 标签
- 引文：居中 + 「」包裹 + 红色引号

### 适用场景
- 深度长文（1000+ 字）
- 知识性 / 文化性 / 哲学性内容
- 需要权威感、克制感
- 中性、严肃题材

### 关键技术要点
- 所有元素使用 `reveal` class 配合 IntersectionObserver
- 章节用 `.rule` 组件：编号 + 日文 + 横线 + 英文
- 大数字（如性能指标）用衬线 36px + 单位小字
- 时间线用三列网格：年 + 事件 + 阶段标签

---

## 2. 动漫风（anime）

**对应文件**：`assets/templates/02-anime.html`

### 视觉特征
- 字体：Zen Maru Gothic（圆体）+ DotGothic16（像素）+ M PLUS Rounded 1c
- 配色：天空蓝、暖阳黄、樱花粉、薰衣草紫、薄荷绿、奶油色背景
- 装饰：飘浮的 ✦★☾、3px 黑边 + 偏移阴影（贴纸感）
- 元素：圆形头像 emoji、对白气泡、徽章、像素风数字
- 渐变：粉→紫→墨的彩虹标题

### 适用场景
- 教程 / 学习笔记
- 轻松活泼的科普
- 面向年轻受众
- 二次元 / 游戏 / 文化娱乐题材

### 关键技术要点
- 所有卡片 `box-shadow: 4px 4px 0 black`（贴纸效果）
- 标题做 `background-clip: text` 渐变
- 装饰 emoji 使用 `position: absolute; animation: floaty`
- 数字指标用大号圆体（48-56px）
- 入口用浮动坐标 `clamp` 防止重叠

---

## 3. 科技风（tech）

**对应文件**：`assets/templates/03-tech.html`

### 视觉特征
- 字体：Instrument Serif（衬线标题）+ Inter（无衬线正文）+ JetBrains Mono（数字）
- 配色：纯黑 `#0a0a0a` 背景 + 米白文字 + 绿松石 `#10a37f` 口音
- 装饰：固定网格底纹（80px）+ 右上角绿色径向辉光
- 指标：4 列网格 + sparkline 折线（SVG inline）
- 导航：sticky + backdrop-filter blur 毛玻璃
- 章节：编号 + 极简英文小标

### 适用场景
- 技术框架 / 库 / 工具分析
- 产品发布 / 工程报告
- 严肃技术受众
- 暗色主题偏好场景

### 关键技术要点
- 背景网格用 `body::before` + 80px linear-gradient
- 辉光用 `body::after` + radial-gradient
- sparkline 是 inline `<svg>` 的 `polyline`
- 时间线用 hover 时 `padding-left` 增加
- 数字用 `Instrument Serif` 大号 56px
- 章节结尾用 `em` 标签 + 绿松石色高亮

---

## 4. 炫酷风（dazzle）

**对应文件**：`assets/templates/04-dazzle.html`

### 视觉特征
- 字体：Bebas Neue（巨型展示）+ Oswald + Space Grotesk + JetBrains Mono
- 配色：纯黑背景 + 红 `#ff2d2d` + 橙 `#ff5500` + 金 `#ffb800`
- 装饰：噪点 SVG overlay、滚动 ticker、Live 指示灯、描边空心字
- 标题：clamp 14vw 自适应 + 渐变填充 + stroke 双层效果
- 章节：纯大写英文 + 序号 + 电影感

### 适用场景
- 重大发布 / 行业事件
- 品牌宣传 / 营销报告
- 需要视觉冲击的场合
- 暗色 / 硬核 / 极致风格

### 关键技术要点
- 噪点用 SVG data URI（feTurbulence）
- ticker 用 CSS animation 横向滚动
- 标题用 `-webkit-text-stroke` 制作描边效果
- Live 圆点用 `box-shadow` 发光
- 章节编号格式：`// 03 · CHRONOLOGY`
- 链接 hover 时 `padding-left` 渐进

---

## 5. 孟菲斯风（memphis）

**对应文件**：`assets/templates/05-memphis.html`

### 视觉特征
- 字体：Archivo Black（标题）+ Space Grotesk（正文）+ Lobster（手写）+ DM Mono
- 配色：黄 `#ffd23f` / 粉 `#ff5b94` / 蓝 `#3da5ff` / 薄荷 `#4dd6b0` / 紫 `#9b6dff`
- 装饰：3px 黑边 + 5-6px 黑色硬阴影、随机旋转 -3°/1.5°、便利贴纸胶带、图钉
- 元素：圆形 / 三角 / 菱形 / 锯齿 / 波浪线 ∿∿∿
- 布局：故意错位但有规律

### 适用场景
- 设计 / 创意 / 艺术类内容
- 需要活泼、随性气质
- 节日 / 活动 / 限量发布
- 1980s 复古主题

### 关键技术要点
- 所有卡片用 `transform: rotate()` 故意倾斜
- `box-shadow: 5px 5px 0 black` 硬阴影
- 便利贴用 `::before` 伪元素做胶带
- 图钉用 `::after` 伪元素做圆点 + 内阴影
- 标题用 `transform: rotate(-2deg) skewX(-3deg)` 异形
- 圆形装饰用 border-radius，三角用 border 技巧

---

## 6. 新丑风（neo-brutalism）

**对应文件**：`assets/templates/06-neo-brutalism.html`

### 视觉特征
- 字体：Press Start 2P（标题）+ VT323（正文）+ Comic Neue（趣味）+ DM Mono
- 配色：纸色 `#fafafa` 背景 + 黑墨 + 警示黄 `#ffe600` + 危险红 `#ff003c` + 酸性绿 `#ccff00` + 青色 `#00f0ff`
- 装饰：扫描线 overlay、自定义十字光标、⚠ 警告条、CONFIDENTIAL 红章
- 元素：故意不和谐的字体混搭、像素字标题、密文盖章
- 氛围：DIY、印刷品、地下杂志

### 适用场景
- 个人随笔 / 强烈观点
- 反精致 / 黑客松 / 极客文化
- 需要反主流气质
- 文化批评 / 政治评论

### 关键技术要点
- 扫描线用 `repeating-linear-gradient` 1px 间隔
- 自定义光标用 SVG data URI
- 红色 CONFIDENTIAL 章用 `transform: rotate(8deg)` 模拟盖章
- ticker 用紧急红色背景 + 双 ⚠ 符号
- 标题 strike 用黑底白字 `<span>` 包裹
- 红色「Red Zone」是高饱和度全宽 section

---

## 风格选择决策树

生成报告时按以下顺序判断：

```
1. 内容性质是什么？
   ├── 严肃技术 → tech
   ├── 知识文化 → japanese-magazine
   ├── 创意设计 → memphis
   ├── 轻松科普 → anime
   ├── 重大发布 → dazzle
   └── 强烈观点 → neo-brutalism

2. 目标读者是谁？
   ├── 工程师 / 极客 → tech, neo-brutalism
   ├── 设计师 / 创意人 → memphis, dazzle
   ├── 知识工作者 → japanese-magazine
   ├── 学生 / 年轻人 → anime, memphis
   └── 高管 / 决策者 → tech, dazzle

3. 用户是否指定了风格？
   ├── 是 → 用用户指定的
   ├── 否 → 按内容性质和读者推断
   └── 不确定 → 给用户 2-3 个选项
```

## 内容拆解通用映射

不论选择哪种风格，内容都会被拆解为以下结构化模块：

| 模块 | 用途 | 出现位置 |
|------|------|----------|
| Hero 标题区 | 主标题、副标题、简介 | 顶部 |
| Manifesto | 核心观点 / 立场 | 紧接 Hero |
| 4 项关键指标 | 性能 / 数据 / 关键数字 | 第 2 段 |
| 3 列特性对比 | 三个并列视角 | 第 3 段 |
| 时间线 | 发展历程 / 阶段 | 第 4 段 |
| 引言 | 名人 / 创始人金句 | 段落过渡 |
| 结语 | 总结 + 收束 | 末尾 |

## 技术统一规范

所有模板必须遵守：

1. **响应式**：使用 CSS Grid + clamp()，移动端优雅降级
2. **入场动效**：IntersectionObserver + `.reveal` class，淡入 + 位移
3. **字体加载**：Google Fonts `<link>` 在 `<head>`，preconnect 优化
4. **零依赖**：纯 HTML + CSS + Vanilla JS，不引用任何前端框架
5. **可访问**：对比度 ≥ 4.5:1，hover 状态明显，键盘可聚焦
6. **资源本地化**：除 Google Fonts 外不加载外部资源
