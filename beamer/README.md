# 路线 1：Beamer（学术 PDF）

## 目标

用 LaTeX Beamer 生成**学术风格 PDF**，展示 Agent 编写 `.tex`、编译与版式修正闭环。

## 推荐 Skill

- [Noi1r/beamer-skill](https://github.com/Noi1r/beamer-skill) — 全生命周期（create / compile / review）
- [Faust-Donf/beamer-academic](https://github.com/Faust-Donf/beamer-academic) — 论文/答辩一键生成

## 目录规划

```
beamer/
├── README.md
└── slides/          # 在此放置 main.tex 与图片资源
    └── .gitkeep
```

## 快速编译（示例）

```bash
cd slides
latexmk -xelatex -interaction=nonstopmode main.tex
```

## Agent 提示词

见 [docs/02-示范案例与视频脚本提纲.md](../docs/02-示范案例与视频脚本提纲.md) 第五节「Beamer」模板。
