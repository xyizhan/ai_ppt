# 调研汇总：AI Agent 快速制作 PPT 的三套思路

> 更新日期：2026-06-04  
> 目标读者：计划用 Cursor / Codex / Claude Code 做 PPT 示范与视频录制的开发者  
> 参考索引：[AI-Presentation-Builders-Index](https://github.com/danielrosehill/AI-Presentation-Builders-Index)（2026-04 策展）

---

## 1. 总览：为什么分三条路线？

| 维度 | Beamer（PDF） | PPTX | HTML |
|------|---------------|------|------|
| **最终交付** | PDF，排版稳定 | `.pptx`，Office/WPS 可编辑 | 浏览器打开，可托管静态站 |
| **公式与引用** | 极强（LaTeX 原生） | 较弱，需 OMML/图片 | 中等（MathJax/KaTeX） |
| **品牌模板** | 自定义 `.sty` / 主题 | 企业 `.pptx` 母版 | CSS / 组件主题 |
| **Agent 友好度** | 纯文本 `.tex`，diff 清晰 | 需 Skill + 脚本管线 | Markdown/JSON/HTML，diff 清晰 |
| **放映环境** | PDF 阅读器 / 投影仪 | PowerPoint | 任意现代浏览器 |
| **你的熟练度** | ★★★ 主力 | ★★ 通用交付 | ★★ 技术分享 |

**结论（针对本示范仓库）：**

- **路线 1（Beamer）** 最适合展示「学术质量 + Agent 写 LaTeX + 自动编译纠错」。
- **路线 2（PPTX）** 最适合展示「商业可编辑交付 + 文档一键转幻灯片」。
- **路线 3（HTML）** 最适合展示「开发者工作流 + 版本控制 + 在线放映」。

---

## 2. 路线一：学术风格（Beamer → PDF）

### 2.1 常用实现方法

1. **手写 / Agent 生成 `main.tex`**
   - 使用 `beamer` 文档类、`\frame`、`\pause`、区块环境、`TikZ` 绘图。
   - 中文通常用 **XeLaTeX + `ctex`** 或 `xeCJK`。
2. **从论文/报告迁移**
   - 将 `.tex` 章节改为 `\section` + 逐页 `\begin{frame}`。
   - 图表用 `\includegraphics`，公式用 `equation`/`align`。
3. **编译链**
   - 推荐：`latexmk -xelatex` 或 Skill 规定的「三遍 xelatex + bibtex」。
4. **质量闭环**
   - 文本：`chktex` / Skill 内置 `validate`
   - 版式：PDF 视觉审查（部分 Skill 集成 `mcp-pdf-vision` 或截图人工看）

### 2.2 与 AI Agent 协作的典型流程

```mermaid
flowchart LR
  A[主题/论文/大纲] --> B[Agent 写 Beamer .tex]
  B --> C[XeLaTeX 编译]
  C --> D{错误/溢出?}
  D -->|是| B
  D -->|否| E[PDF 交付]
```

**在 Cursor / Codex 中的用法：**

- 将本仓库 `beamer/` 作为工作目录，对 Agent 说：「按 Madrid 主题做 15 页组会 slides，每页一个 takeaway」。
- 安装 **Beamer Skill** 后，Agent 会按 Skill 里的动作（`create` / `compile` / `review`）分步执行，而不是一次性瞎写 500 行。

### 2.3 热门开源 Skill / 项目（GitHub）

| 项目 | Stars 量级 | 定位 | 链接 |
|------|------------|------|------|
| **beamer-skill** | 社区增长中 | Beamer 全生命周期：创建、编译、排版审计、TikZ、教学向 review | [Noi1r/beamer-skill](https://github.com/Noi1r/beamer-skill) |
| **beamer-academic** | 中等 | **论文 → 答辩 PPT** 一键流水线，13 种版式、5 配色，面向 Claude/Codex | [Faust-Donf/beamer-academic](https://github.com/Faust-Donf/beamer-academic) |
| **beamer-skill**（教学向） | — | 协作式讲义、phase gate、质量打分 | 同上 |

**beamer-skill 核心能力（摘要）：**

| 动作 | 作用 |
|------|------|
| `create [topic]` | 分阶段：材料分析 → 需求访谈 → 结构 → 草稿 → 质量环 |
| `compile [file]` | 三遍 XeLaTeX + bibtex + 编译后诊断 |
| `review` / `audit` | 语法、溢出、版式视觉审计 |
| `tikz` / `visual-check` | 图示与 PDF 视觉核验 |

**beamer-academic 用法要点：**

1. 将 Skill 目录放入 `~/.claude/skills/` 或 Codex 配置的 skills 路径。
2. 提供论文（`.tex` / `.docx` / `.pdf`），Agent 询问学校、姓名、导师、配色。
3. 全自动生成 Beamer 工程；支持**按页码**自然语言修改，无需手写 LaTeX。

### 2.4 路线一推荐工具链（本仓库示范）

```bash
# 系统依赖（macOS 示例）
brew install --cask mactex-no-gui   # 或完整 MacTeX
# Agent：安装 beamer-skill 或 beamer-academic
git clone https://github.com/Noi1r/beamer-skill.git ~/.cursor/skills/beamer-skill
# 在 Cursor 中对 beamer/slides/ 说：「compile main.tex」
```

---

## 3. 路线二：标准 PPTX

### 3.1 常用实现方法（由浅到深）

| 层级 | 技术 | Agent 角色 | 输出质量 |
|------|------|------------|----------|
| L1 脚本式 | `python-pptx` / **PptxGenJS** | 写 Python/JS 按页 add_slide | 稳定但偏朴素 |
| L2 模板式 | 已有 `.pptx` **Slide Master** | 只填占位符，保留企业 VI | 最适合公司模板 |
| L3 设计稿式 | HTML/SVG 设计 → 转 PPTX | Agent 做版式，脚本做矢量化 | 接近设计稿 |
| L4 Agentic | 多轮规划、评测、改写 | 反思式生成（研究型框架） | 上限高、耗时长 |

### 3.2 与 AI Agent 协作的典型流程

```mermaid
flowchart TB
  subgraph input [输入]
    MD[Markdown 大纲]
    DOC[PDF/DOCX/URL]
  end
  subgraph agent [Agent + Skill]
    PLAN[大纲 / 叙事结构]
    GEN[生成页面内容]
    QA[版式 QA]
  end
  subgraph output [输出]
    PPTX[可编辑 .pptx]
  end
  MD --> PLAN
  DOC --> PLAN
  PLAN --> GEN --> QA --> PPTX
```

### 3.3 热门开源 Skill / 项目

#### A. 原生可编辑 PPTX（社区最火工作流）

| 项目 | Stars | 特点 |
|------|-------|------|
| **ppt-master** | ~19k+ | 文档 → **真实 DrawingML 形状**（非贴图）；Skill 驱动；`python-pptx` + SVG 管线 | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) |

**使用方法（ppt-master）：**

```bash
git clone https://github.com/hugohe3/ppt-master.git
cd ppt-master && pip install -r requirements.txt
# 在 Cursor 中打开 ppt-master，对 Agent 说：
# 「用 ppt-master skill，把这份 PDF 做成 16:9 商务风 PPT」
# 输出通常在 exports/*.pptx
```

要点：

- 需要 **Python 3.10+**，依赖见上游 `requirements.txt`。
- 核心是仓库内 **`skills/ppt-master/SKILL.md`**，Agent 按步骤：解析文档 → 分镜 → SVG 设计 → 转原生 pptx。
- 默认生成**两份**：原生形状 `.pptx` + `_svg.pptx` 参考版（Office 2016+）。

#### B. 模板母版 / 咨询风格

| 项目 | Stars | 特点 |
|------|-------|------|
| **pptx-from-layouts-skill** | ~50+ | Markdown → **真实占位符布局**，非文字压在图上 | [tristan-mcinnis/pptx-from-layouts-skill](https://github.com/tristan-mcinnis/pptx-from-layouts-skill) |
| **presentation-skills** | 活跃 | 含 `ppt-polished-deck-collab` 等，商业/学术 polished deck | [Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills) |

**pptx-from-layouts 用法：**

1. 安装 Skill 到 `.claude/skills/` 或 Codex skills 目录。
2. **一次性**：用子 agent `pptx-template-onboarder` 分析你的模板 `.pptx`，生成 profile。
3. 写 `outline.md`（含 visual type、排版标记如 `{blue}`）。
4. 生成 deck → `pptx-deck-qa` 做验证与修补。

#### C. 设计 Agency 级（HTML → SVG → PPTX）

| 项目 | 特点 |
|------|------|
| **ppt-agent-skill** | 6 步 pipeline；26 风格；Bento 布局；HTML→SVG→可编辑矢量 | [Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill) |
| **Powerpoint-Generator** | ppt-agent-skill 分支，强调双通道导出 | [CerealAxis/Powerpoint-Generator](https://github.com/CerealAxis/Powerpoint-Generator) |

**典型一句话用法：**

> 「用 ppt-agent-skill，科技深色风，给 investors 做 12 页产品发布 deck。」

Agent 会走：需求 → 调研 → 大纲 → 策划稿 → HTML 设计稿 → SVG/PPTX 后处理。

#### D. 学术研究型 Agent 框架

| 项目 | Stars | 特点 |
|------|-------|------|
| **PPTAgent** | ~4k+ | 反思式生成；PPTEval；支持 MCP；EMNLP/ACL 相关 | [icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent) |
| **academic-pptx-skill** | — | 学术叙事、action title、引用规范 | [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) |

适合视频里「对比：工作流 Skill vs 研究型 Agent 框架」的 30 秒提及，不必作为首推上手路径。

### 3.4 路线二选型建议（针对你的分享）

| 你想展示什么 | 推荐项目 |
|--------------|----------|
| 从 PDF/论文快速出**能改字**的 PPT | **ppt-master** |
| 公司有固定 `.pptx` 模板 | **pptx-from-layouts-skill** |
| 视觉冲击、设计系统 | **ppt-agent-skill** |
| 学术叙事 + PPTX（非 Beamer） | **academic-pptx-skill** |

---

## 4. 路线三：HTML 格式演示

### 4.1 常用实现方法

| 框架 | 源文件 | 构建 | 适合 Agent 的原因 |
|------|--------|------|-------------------|
| **reveal.js** | HTML 或 Markdown | 静态托管 | 生态最大，Skill 多 |
| **Slidev** | `slides.md` + Vue | Vite | 开发者友好，diff 极简 |
| **Marp** | Markdown + `---` 分页 | CLI / VS Code | 轻量，MCP/Skill 多 |
| **自研 HTML** | 纯 HTML/CSS | 无构建 | Skill 直接写单文件 |

### 4.2 与 AI Agent 协作的典型流程

```mermaid
flowchart LR
  A[大纲 / 文档] --> B[Agent 写 slides.md 或 index.html]
  B --> C[npm run dev / 静态打开]
  C --> D[浏览器放映 / 导出 PDF]
```

### 4.3 热门框架与 Skill

#### 基础框架（必知）

| 项目 | Stars 量级 | 链接 |
|------|------------|------|
| reveal.js | ~71k | [hakimel/reveal.js](https://github.com/hakimel/reveal.js) |
| Slidev | ~46k | [slidevjs/slidev](https://github.com/slidevjs/slidev) |
| Marp | ~12k | [marp-team/marp](https://github.com/marp-team/marp) |

#### Agent Skill / 生成器

| 项目 | 说明 |
|------|------|
| **visual-explainer** | Index 中 adoption 最高的 HTML 讲解/幻灯 Skill 之一 | [nicobailon/visual-explainer](https://github.com/nicobailon/visual-explainer) |
| **revealjs-skill** | 专精 reveal.js 输出 | [ryanbbrown/revealjs-skill](https://github.com/ryanbbrown/revealjs-skill) |
| **marp-slides** | 22+ 示例 deck、图表、主题 | [robonuggets/marp-slides](https://github.com/robonuggets/marp-slides) |
| **frontend-slides-editable** | 浏览器内拖拽编辑 + PPTX→Web | [archlizheng/frontend-slides-editable](https://github.com/archlizheng/frontend-slides-editable) |
| **slide-creator** | AI 规划 + 风格发现 + 可导出 PPTX | [kaisersong/slide-creator](https://github.com/kaisersong/slide-creator) |
| **agentic-presentation-builder** | JSON schema → reveal.js | [neuromechanist/agentic-presentation-builder](https://github.com/neuromechanist/agentic-presentation-builder) |

#### MCP（可选）

- **marp-mcp**：Agent 通过 MCP 增删改 Marp  deck — [masaki39/marp-mcp](https://github.com/masaki39/marp-mcp)

### 4.4 三条 HTML 子路线怎么用

**reveal.js（通用推荐）**

```bash
npm install reveal.js
# 或让 Agent 生成 standalone index.html（CDN 版）
# 放映：浏览器打开；导出 PDF：?print-pdf 或 chrome headless
```

**Slidev（技术分享推荐）**

```bash
npm init slidev@latest
# 编辑 slides.md，npm run dev → localhost 放映
# Agent 指令示例：「把 docs/01-调研汇总 改成 20 页 Slidev，深色主题」
```

**Marp（最快上手）**

```bash
npm i -g @marp-team/marp-cli
marp slides.md -o deck.html
# 配合 marp-slides skill 可一键套用主题与图表组件
```

### 4.5 路线三选型建议

| 场景 | 推荐 |
|------|------|
| 通用技术演讲、要插件生态 | reveal.js + revealjs-skill |
| 工程师例会、代码高亮 | Slidev |
| 轻量 Markdown、VS Code 党 | Marp + marp-slides |
| 架构图、评审、计划说明 | visual-explainer |

---

## 5. Skill 是什么？如何安装到 Cursor / Codex？

### 5.1 概念

- **Skill** = 一个目录 + `SKILL.md`（YAML frontmatter + Markdown 工作流）。
- 遵循 [agentskills.io](https://agentskills.io) 开放标准，**同一份 Skill** 可在 Claude Code、Cursor、Codex CLI、Copilot 等多处复用。
- Agent 根据 `description` **自动触发**，或在对话中显式点名。

### 5.2 安装通用步骤

```bash
# 1. 克隆 Skill 仓库
git clone https://github.com/hugohe3/ppt-master.git /path/to/skills/ppt-master

# 2. 放到 Agent 扫描目录（任选其一，以你用的工具文档为准）
# Cursor:     ~/.cursor/skills/ 或项目 .cursor/skills/
# Claude:     ~/.claude/skills/
# Codex CLI:  项目 AGENTS.md 中声明的 skills 路径

# 3. 重启 Agent / 新开对话

# 4. 显式调用示例
# 「使用 ppt-master skill，根据 @docs/01-调研汇总.md 做 10 页中文商务风 PPT」
```

### 5.3 Skill 与 MCP 的分工

| 组件 | 提供什么 |
|------|----------|
| **Skill** | 方法论：步骤、检查清单、何时用何种版式 |
| **MCP** | 工具接口：读 PDF、调 API、写文件、编译 LaTeX |

最佳实践：**Skill 编排流程 + MCP 提供能力**（例如 Marp MCP + marp-slides skill）。

---

## 6. 三条路线横向对比（便于分享一页表）

|  | Beamer | PPTX | HTML |
|--|--------|------|------|
| **首选 Agent 产物** | `.tex` | `.pptx` / 中间 SVG | `.md` / `.html` |
| **推荐 Skill** | beamer-academic / beamer-skill | ppt-master / pptx-from-layouts | Slidev / marp-slides / revealjs-skill |
| **编译命令** | `latexmk -xelatex` | `python scripts/...`（因项目而异） | `slidev` / `marp` / 无 |
| **观众能否离线改** | 需 LaTeX 环境 | PowerPoint 即可 | 需编辑器或 Agent |
| **视频演示亮点** | 公式+学术排版 | 真实可点选形状 | 浏览器全屏+动画 |

---

## 7. 本仓库示范案例建议（与视频对齐）

1. **同一份内容**（建议用本仓库 `docs/01-调研汇总` 的精简版，约 8–12 页叙事）。
2. **三次生成**：
   - `beamer/`：Beamer PDF（强调 compile 纠错循环）；
   - `pptx/`：ppt-master 或 pptx-from-layouts（强调可编辑形状）；
   - `html/`：Slidev 或 Marp（强调 `npm run dev` 即时预览）。
3. **结尾对比**：编辑成本、公式、模板、放映环境。

详细分镜见 [02-示范案例与视频脚本提纲.md](./02-示范案例与视频脚本提纲.md)。

---

## 8. 参考链接速查

- 策展索引：[danielrosehill/AI-Presentation-Builders-Index](https://github.com/danielrosehill/AI-Presentation-Builders-Index)
- ppt-master：[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)
- PPTAgent：[icip-cas/PPTAgent](https://github.com/icip-cas/PPTAgent)
- presentation-skills：[Sven-LI-sankyuu/presentation-skills](https://github.com/Sven-LI-sankyuu/presentation-skills)
- ppt-agent-skill：[Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill)
- beamer-skill：[Noi1r/beamer-skill](https://github.com/Noi1r/beamer-skill)
- beamer-academic：[Faust-Donf/beamer-academic](https://github.com/Faust-Donf/beamer-academic)
- reveal.js：[hakimel/reveal.js](https://github.com/hakimel/reveal.js)
- Slidev：[slidevjs/slidev](https://github.com/slidevjs/slidev)

---

## 9. 下一步（在本仓库内落地）

- [ ] `beamer/`：放置最小 Beamer 模板 + Agent 提示词示例
- [ ] `pptx/`：链接 ppt-master 子模块或文档化 clone 路径
- [ ] `html/`：初始化 Slidev 或 Marp 最小工程
- [ ] 录制：按 `docs/02` 分镜执行三次端到端生成
