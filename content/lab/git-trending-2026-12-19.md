---
title: "GitHub Trending 每日趋势 · 2026-12-19"
date: 2026-12-19T01:36:10+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

# 今日 GitHub Trending 点评：大家都在给编码 agent「装技能」

今天的榜单几乎被同一件事占满：把可复用的 skills、插件和工作流打包成能直接装进编码 agent 的目录，覆盖 Claude Code、Codex、Gemini 等不同生态，连「最佳实践」本身都被整理成了仓库。另一小部分则是老牌基础设施——语言解释器、数据目录、辅助驾驶系统和会议笔记工具，它们的日增星数远不及前者，但都在解决具体而长期的问题。

### 1. [mattpocock/skills](https://github.com/mattpocock/skills)
`Shell · 总星 351,815 · 今日 +1,242`

作者从自己 `.agents` 目录里公开的日常 agent 技能集，主打「小而可改、可组合」，README 明确说适用于任何模型，并刻意与 GSD、BMAD、Spec-Kit 这类「接管整个流程」的方案划清界线。安装有两种路径：插件形式会自动更新，`skills.sh` 则把可编辑文件复制进你的项目、由你手动维护。README 特别提醒每个 agent 只选一种装法，两种都装会让每个 skill 出现两份。适合已经在用 Claude Code、Codex 或 Copilot 写真实项目、想按自己习惯改造技能的人。

### 2. [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
`TypeScript · 总星 3,670 · 今日 +768`

Cinetic v3 是一个面向编码 agent 的动效设计 skill：你给 agent 一份发布、功能演示或产品更新的 brief，Cinetic Studio 帮它写脚本、做动画、跟着音乐剪辑并检查导出，交付的是成片加可修改的代码。安装方式可以是终端里装独立 skill、把 `skills/cinetic-studio` 拷进 agent 的 skills 目录，或用 Codex / Claude Code 插件（插件里还带 Cinetic 2 的 Remotion kit）。适合需要快速产出 1080p 宣传片、又希望后续能改代码而不是从头重做的人。

### 3. [openai/plugins](https://github.com/openai/plugins)
`JavaScript · 总星 11,892 · 今日 +1,117`

这是 Codex 插件示例的精选集合，每个插件放在 `plugins/<name>/` 下，必须带 `.codex-plugin/plugin.json` 清单，并可选配 `skills/`、`.app.json`、`.mcp.json`、`agents/`、`commands/`、`hooks.json`、`assets/` 等配套文件。仓库里的 marketplace 索引在 `.agents/plugins/marketplace.json`，使用 API key 登录的用户则有单独的 `api_marketplace.json`。示例覆盖 figma、notion、build-ios-apps、build-macos-apps、build-web-apps、expo、netlify、remotion 等场景。适合想照着现成结构写自己 Codex 插件、或想搞清楚插件目录该怎么组织的人。

### 4. [php/php-src](https://github.com/php/php-src)
`C · 总星 41,960 · 今日 +41`

PHP 解释器本身的源码仓库，README 里对这门语言的定位很直接：快速、灵活、务实，尤其适合 Web 开发。它采用 Modified BSD（BSD-3-Clause）许可，普通用户通常不需要来这里，README 给出的路径是 Windows 用 windows.php.net 的预编译包，其他平台看 php.net 的安装章节；需要自己从源码构建或改解释器的人才需要克隆它。适合 PHP 内核贡献者、发行版打包者和需要自编译特殊构建的团队。

### 5. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
`Python · 总星 6,471 · 今日 +711`

Google 官方整理的 Gemini API、SDK 与模型交互技能库，出发点写得很清楚：模型的知识停在训练那一刻，而 SDK 变更和最佳实践变化很快，skill 就是给 agent 补这段上下文。README 给出了评估结果——加上这个 skill 后，agent 生成符合最佳实践的 API 代码的能力在 Gemini 3 Flash 上达到 87%、在 Gemini 3.1 Pro 上达到 96%。适合正在用 Gemini API 开发应用、又不想让 agent 凭旧记忆瞎写调用的开发者。

### 6. [commaai/openpilot](https://github.com/commaai/openpilot)
`Python · 总星 65,729 · 今日 +715`

openpilot 定位是「机器人操作系统」，目前最实际的用途是给 325 多款支持车型升级辅助驾驶能力。要在车上用起来，README 列了四件必需品：comma four 设备、通过 `openpilot.comma.ai` 安装发布版软件、一辆受支持的车型，以及连接设备与车辆的 car harness。README 也直说了其他硬件虽然能跑，但不是即插即用。适合支持车型的车主，以及想研究辅助驾驶系统实现的开发者。

### 7. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
`HTML · 总星 73,285 · 今日 +1,179`

副标题是「from vibe coding to agentic engineering」，内容是把 Claude Code 的各类机制——subagents、commands、skills、编排工作流（orchestration workflow）和技巧——按文件位置和用法整理成表格与标签页。比如 subagents 对应 `.claude/agents/*.md`，仓库里每个标签都链到具体来源，README 还专门提示先去读「How to Use」一节再动手。适合已经用上 Claude Code、想把零散试出来的用法换成成体系做法的人。

### 8. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 340,289 · 今日 +715`

它自称是一套「完整的软件开发方法论」：由一组可组合的 skill 加上初始指令构成，指令的作用是确保 agent 真的会去用这些 skill。安装说明覆盖了相当长的 agent 清单，从 Claude Code、Codex（App 与 CLI）、Cursor、Gemini CLI、GitHub Copilot CLI 到 OpenCode、Qwen Code、Kimi Code 等，README 还包含基本工作流和「出问题怎么办」章节。适合希望团队不管换哪个 agent 都按同一套流程推进、而不是每次重新调教的人。

### 9. [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog)
`Java · 总星 3,866 · 今日 +112`

一个面向数据与 AI 的开放式多模态目录，用统一接口治理、审计和保护表格数据、非结构化资产、agent、MCP 以及各类 AI 资产。它提供 OpenAPI 规范和 Apache 2.0 的开源实现，并兼容 Apache Hive metastore API 与 Apache Iceberg REST catalog API；格式上通过 UniForm 支持 Delta Lake、Iceberg、Hudi，也支持 Parquet、JSON、CSV 等。README 注明它是 LF AI & Data Foundation 下的 sandbox 项目，Unity Ontology 仍是原型、计划在 1.0 提供。适合需要给多引擎、多格式数据加一层统一权限与元数据管理的数据平台团队。

### 10. [fastrepl/anarlog](https://github.com/fastrepl/anarlog)
`Rust · 总星 10,404 · 今日 +16`

本地优先的开源 AI 会议笔记工具，README 直接把它定位成 Granola 的替代品：不派机器人进会议，而是听设备音频，可以在本机完成转写，笔记存在本地 SQLite 里。下载方面，macOS 15 及以上有 DMG，Windows 和 Linux 构建标注为 beta。适合在意会议内容不外传、又不想在通话里多出一个 bot 的团队和个人。
