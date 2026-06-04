# AI PPT 示范仓库 — Agent 指南

本仓库用于演示 **Cursor / Codex / Claude Code** 在三种 PPT 路线上的工作流。

## 仓库目标

- `docs/`：调研与视频脚本（优先阅读 `docs/01-调研汇总-三套PPT制作思路.md`）
- `beamer/`：LaTeX Beamer → PDF
- `pptx/`：可编辑 `.pptx`（常配合外部 ppt-master 等 Skill）
- `html/`：Slidev / Marp / reveal.js

## 工作约定

1. **最小改动**：只修改与用户当前路线相关的目录。
2. **中文内容**：示范幻灯片默认简体中文，除非用户指定英文。
3. **可复现**：命令写入对应子目录 README；大产物放 `exports/` 或 gitignore 路径。
4. **不提交密钥**：勿将 API Key 写入仓库；`.env` 已忽略。

## 推荐 Skill（按需克隆到 `~/.cursor/skills/`）

- Beamer：`Noi1r/beamer-skill` 或 `Faust-Donf/beamer-academic`
- PPTX：`hugohe3/ppt-master`、`tristan-mcinnis/pptx-from-layouts-skill`
- HTML：`robonuggets/marp-slides` 或 Slidev 手写 `slides.md`

## 编译与验证

| 路线 | 验证命令 |
|------|----------|
| Beamer | `latexmk -xelatex` in `beamer/slides/` |
| PPTX | 在 PowerPoint 中打开并检查文本框可编辑 |
| HTML | `npm run dev`（Slidev）或 `marp slides.md` |
