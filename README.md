# Skills

个人 Skills 收藏与自用仓库：根目录存放自己维护和修改的 skill，`.agents/skills/` 存放经测试后留用的第三方 skill，来源与版本由 [`skills-lock.json`](./skills-lock.json) 记录。

## 目录结构

```text
.
├── teach/                  # 自用 Skills（根目录）
├── brainstorming/
├── .agents/
│   └── skills/             # 第三方 Skills
│       ├── find-skills/
│       ├── ip-as-logo/
│       └── logo-design/
├── skills-lock.json        # 第三方 Skills 的来源与版本锁定
└── README.md
```

> 注：测试 skill 过程中产生的临时输出目录不收录进索引，测试完成后手动清理。

## 自用 Skills

| 名称 | 适用环境 | 简介与功能 | 来源与改动 | 备注 |
| --- | --- | --- | --- | --- |
| [`teach`](./teach/SKILL.md) | Gemini 网页端 / 客户端 + NotebookLM | 面向多轮学习的任务驱动导师：按学习目标与 ZPD（最近发展区）拆解短课，输出自包含交互式 HTML 课程与检索练习 | 基于 [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) 的 `teach` 修改；改为无本地文件系统依赖，通过 NotebookLM 4 份 `[STATE]` 文档持久化进度 | 需配合同目录下的 4 份 `*-FORMAT.md` 使用 |
| [`brainstorming`](./brainstorming/SKILL.md) | Gemini 网页端 / 客户端（非 Agent） | 创意与方案设计前的对齐流程：先澄清目标与背景，再给出多方案权衡与设计稿，确认后再推进 | 基于 [obra/superpowers](https://github.com/obra/superpowers) 的 `brainstorming` 修改；面向非 Agent 网页端/客户端直接调用，设计稿输出适配对话、Canvas 与 Google Docs | 适合非 trivial 任务与方案讨论 |

## 自用 Skills 详述

### `teach`

- **原版来源**：[mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach) (`skills/productivity/teach`)
- **主要修改**：去掉本地文件读写与终端假设，改为「一个学习主题 = 一个 NotebookLM 笔记本」。使用 4 份平铺 `[STATE]` Markdown 文档记录状态（[`MISSION-FORMAT.md`](./teach/MISSION-FORMAT.md)、[`RESOURCES-FORMAT.md`](./teach/RESOURCES-FORMAT.md)、[`GLOSSARY-FORMAT.md`](./teach/GLOSSARY-FORMAT.md)、[`LEARNING-RECORDS-FORMAT.md`](./teach/LEARNING-RECORDS-FORMAT.md)），并约定启动时强制读取状态、严格引用防幻觉、Tufte 风格自包含交互式 HTML 课程，以及课后回写代码块协议。
- **使用方式**：在 NotebookLM 中创建学习笔记本并导入参考资料；将 `teach/` 下的 `SKILL.md` 和 4 份 `*-FORMAT.md` 提供给 Gemini 网页端/客户端（例如配置为 Gem 或项目指令）后，按提示初始化或继续上次学习；每次学习结束时，把输出的 `[STATE]` 代码块粘贴回对应的 NotebookLM 来源即可。

### `brainstorming`

- **原版来源**：[obra/superpowers](https://github.com/obra/superpowers)
- **主要修改**：改为适合 Gemini 网页端/客户端等非 Agent 环境直接调用，支持在对话、Canvas / 交互式 HTML 预览中协作，并将最终设计文档输出为 Markdown（对话或 Canvas）或导出到 Google Docs / Drive。
- **使用方式**：在 Gemini 网页端/客户端挂载或粘贴 [`brainstorming/SKILL.md`](./brainstorming/SKILL.md)，在开始构建新功能、做方案或规划新项目前直接提出需求，按对话节奏完成需求澄清、方案选择与设计确认。

## 第三方 Skills

仅收录实测效果不错、决定留用的第三方 skill；精确 commit 与 hash 见 [`skills-lock.json`](./skills-lock.json)。

| 名称 | 适用场景 | 简介与功能 | 来源 | 备注 |
| --- | --- | --- | --- | --- |
| [`find-skills`](./.agents/skills/find-skills/SKILL.md) | 发现与安装 Skills | 结合 `skills.sh` 排行榜与 `npx skills` CLI，在开放生态中搜索、安装、检查和更新 skills | [vercel-labs/skills](https://github.com/vercel-labs/skills) (`skills/find-skills`) | — |
| [`ip-as-logo`](./.agents/skills/ip-as-logo/SKILL.md) | 品牌 Logo / App 图标 | 生成两种风格的正方形原创 Logo：`Mascot`（简约吉祥物 IP）与 `App Icon`（轻拟物应用图标），默认给出 3 个方向 × 2 个变体 | [s1dashu/ip-as-logo-skill](https://github.com/s1dashu/ip-as-logo-skill) | 需配合高质量图像生成模型（如 Nano Banana / GPT Image 2） |
| [`logo-design`](./.agents/skills/logo-design/SKILL.md) | 专业 SVG Logo 设计 | 覆盖需求简报、概念生成、SVG 审计、16px/单色/反白测试、展示板与多尺寸导出；内置 1,400+ SVG 参考库与脚本 | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) (`skills/logo-design`) | 内置脚本为无依赖 Python 3 |

## 日常操作速查

### 维护规则

- **新增自用 skill**：放在仓库根目录 `<skill-name>/`，在「自用 Skills」表中补一行，并在「自用 Skills 详述」下补一个简短小节。
- **新增第三方 skill**：用 `npx skills add` 安装到 `.agents/skills/`，测试满意后连同 `skills-lock.json` 一起提交，并在「第三方 Skills」表中补一行。
- **淘汰旧 skill**：不再使用的 skill 直接删除对应目录与表格条目；如需留痕，可在原条目的「备注」列标明 `已归档` 或替代方案。

### 常用命令（Skills CLI）

```bash
# 搜索 skills
npx skills find <query>

# 安装 skill
npx skills add <owner/repo>

# 检查可更新的 skills
npx skills check

# 更新指定 skill（仅项目级加 -p，全局加 -g）
npx skills update <skill> -p
```
