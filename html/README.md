# 路线 3：HTML 网页演示

## 目标

用 **Slidev / Marp / reveal.js** 做浏览器放映的幻灯片，源文件适合 Git diff 与 Agent 迭代。

## 推荐组合

| 工具 | 安装 | 适合 |
|------|------|------|
| **Slidev** | `npm init slidev@latest` | 技术分享、代码高亮 |
| **Marp** | `npm i -g @marp-team/marp-cli` | 轻量 Markdown |
| **reveal.js** | CDN 单文件或 npm | 通用插件生态 |

## 推荐 Skill

- [robonuggets/marp-slides](https://github.com/robonuggets/marp-slides)
- [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill)
- [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer)

## 目录规划

```
html/
├── README.md
├── slidev/          # npm init slidev@latest 生成后移入
└── marp/            # slides.md + marp 主题（可选）
```

初始化 Slidev 示例：

```bash
cd html
npm init slidev@latest slidev -- --force
cd slidev && npm run dev
```

## Agent 提示词

见 [docs/02](../docs/02-示范案例与视频脚本提纲.md) 第五节「HTML」模板。
