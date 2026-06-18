# html-report

把任意用户内容（文章、笔记、想法、数据）拆解为结构化信息，再用 6 套预置风格模板之一生成一份视觉精美、有动效、可直接发布的 HTML 报告。

## 目录结构

```
html-report/
├── SKILL.md                      # 主入口：触发条件 + 工作流 + 验证清单
├── assets/
│   └── templates/                # 6 套预置模板（只读，不要改）
│       ├── 01-japanese-magazine.html
│       ├── 02-anime.html
│       ├── 03-tech.html
│       ├── 04-dazzle.html
│       ├── 05-memphis.html
│       └── 06-neo-brutalism.html
├── references/
│   ├── style-analysis.md         # 6 套风格详细分析
│   └── content-decomposition.md  # 内容拆解方法论
├── evals/
│   └── evals.json                # 5 个测试用例
└── scripts/                      # 占位（未来可加打包/预览脚本）
```

## 6 套风格速查

| # | 风格 | 字体 | 配色 | 适用 |
|---|------|------|------|------|
| 01 | 日式杂志 | Shippori Mincho | 纸 + 墨 + 朱 | 深度长文、知识文化 |
| 02 | 动漫 | Zen Maru Gothic | 天空蓝 + 暖阳黄 + 樱花粉 | 教程科普、年轻受众 |
| 03 | 科技 | Instrument Serif + Inter | 纯黑 + 绿松石 | 技术分析、暗色偏好 |
| 04 | 炫酷 | Bebas Neue | 纯黑 + 红 + 金 | 重大发布、营销报告 |
| 05 | 孟菲斯 | Archivo Black | 撞色（黄/粉/蓝/薄荷/紫） | 设计创意、复古主题 |
| 06 | 新丑 | Press Start 2P | 警示黄 + 危险红 | 个人观点、反精致 |

## 快速使用

1. 读取用户内容
2. 按 `references/content-decomposition.md` 拆解
3. 按 `references/style-analysis.md` 选择风格
4. 读取 `assets/templates/XX.html` 对应模板
5. 替换占位内容，保存为新 HTML
6. 用浏览器打开验证

## 详细文档

- [SKILL.md](./SKILL.md) — 主入口
- [references/style-analysis.md](./references/style-analysis.md) — 风格参考
- [references/content-decomposition.md](./references/content-decomposition.md) — 内容拆解

## 测试

5 个测试用例在 `evals/evals.json`，覆盖全部 6 套风格（其中 anime 教程未在测试中，dev 用）。
