# 路线 2：PPTX（标准 PowerPoint）

## 目标

生成**可在 PowerPoint/WPS 中直接编辑**的 `.pptx`，而非整页截图。

## 推荐 Skill / 项目

| 场景 | 项目 |
|------|------|
| 文档 → 原生形状 PPT | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) |
| 企业模板母版 | [tristan-mcinnis/pptx-from-layouts-skill](https://github.com/tristan-mcinnis/pptx-from-layouts-skill) |
| 高设计质量 | [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) |

## 建议工作区布局

```bash
# 将 ppt-master 克隆到本机 skills 或相邻目录，在 Cursor 中 @ 引用其 SKILL.md
git clone https://github.com/hugohe3/ppt-master.git ~/tools/ppt-master
pip install -r ~/tools/ppt-master/requirements.txt
```

生成物可复制到本仓库：

```
pptx/
├── README.md
└── exports/         # 演示生成的 .pptx（gitignore 已忽略 *.pdf，可按需调整）
```

## Agent 提示词

见 [docs/02](../docs/02-示范案例与视频脚本提纲.md) 第五节「PPTX」模板。
