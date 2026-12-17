---
title: "GitHub Trending 每日趋势 · 2026-12-17"
date: 2026-12-17T09:17:30+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

# 今日 Trending 点评：Agent 的“配套件”占了大半个榜

今天日榜最密集的一类，是围绕编码 agent 的周边设施：插件示例、技能集合、最佳实践整理，以及给 agent 用的 MCP 接口，它们基本都在教人怎么把 agent 用得更顺手，并非模型本身。另一条线是“用 Rust 重写”的老面孔——Minecraft 客户端、Teams 客户端都出现了，主题仍是性能与原生体验。剩下几个偏实用：一个开源 C# IDE、一门 RAG 实战课，以及国产 NPU 上的推理插件。

### 1. [openai/plugins](https://github.com/openai/plugins)
`JavaScript · 总星 10,103 · 今日 +620`

这是 OpenAI 官方整理的 Codex 插件示例集，每个插件放在 `plugins/` 下，必须带一个 `.codex-plugin/plugin.json` 清单，可选配 `skills/`、`.app.json`、`.mcp.json`、插件级 `agents/`、`commands/`、`hooks.json` 等附属文件。README 里列了 figma、notion、build-ios-apps、build-macos-apps、build-web-apps、expo、netlify、remotion 等较完整的例子，可以直接当作写自己插件时的参照模板。适合已经用上 Codex、想把内部工具或工作流包成插件的人。注意它的定位是“示例集合”，想上手得先看懂清单和各附属目录各自管什么。

### 2. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
`Rust · 总星 2,618 · 今日 +825`

一个用 Rust 加 GPUI 写的原生 Microsoft Teams 客户端，覆盖 Windows、Linux、macOS，装好直接用工作账号登录。适合嫌网页版或 Electron 客户端吃内存、想要更轻快桌面聊天窗口的 Teams 用户。README 明确写了它是非官方项目、与微软无关，调用的是和 Teams 网页版相同的 Web API，“随时可能变化”；macOS 版目前还没做公证（notarization），安装方式是从 Releases 下载或走 Homebrew。

### 3. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
`TypeScript · 总星 108,593 · 今日 +2,118`

HeyGen 开源的一套 AI 视频编辑器兼渲染框架（Apache 2.0）：用 HTML、CSS、JavaScript、媒体和可 seek 的动画生成确定性的 MP4，不需要 React。上层可以描述一段视频、导入自己的素材或复刻已有视频，得到可逐帧修改的工程；下层既能本地用 CLI 跑，也能作为 Claude Code、Codex、Cursor 这类 agent 的渲染内核。适合想把视频生产脚本化、或让 agent 直接产出视频的开发者。README 里给了四种用法，按“给人用”还是“给 agent 用”分了场景，选之前值得先看清楚。

### 4. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
`HTML · 总星 71,322 · 今日 +753`

一份 Claude Code 的实践整理，副标题是“from vibe coding to agentic engineering”。仓库把 Subagents（`.claude/agents/*.md`）、Commands、Skills 等能力列成概念表，并附了编排工作流（orchestration-workflow）文档和指向官方文档、作者推文的来源链接。适合已经在用 Claude Code、但还停留在“随口让它写”的阶段，想系统搭建 agent、命令和技能的人。它是一个资料与索引型仓库，README 特意提示先看 “How to Use” 一节，照着走比随手翻文件更有效。

### 5. [mattpocock/skills](https://github.com/mattpocock/skills)
`Shell · 总星 349,625 · 今日 +1,313`

作者从自己 `.agents` 目录里掏出来的日常 agent 技能集，强调“小而好改、可组合、任何模型都能用”。README 里明确对比了 GSD、BMAD、Spec-Kit 这类“接管整个流程”的方案，理由是它们拿走了控制权、流程本身出 bug 时也难修。适合有工程经验、想按自己习惯拼装 agent 工作流的开发者。安装上要注意：插件方式和 skills.sh 方式二选一，作者说两个都装会让每项技能出现两份；它支持 Claude Code、Codex、GitHub Copilot 等。

### 6. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
`Python · 总星 17,965 · 今日 +2,614`

一个面向红队的自主渗透 agent，提供开源的 CLI demo。README 里提到正在把整个项目移植到 Rust，并做跨平台桌面应用；桌面版进度慢，于是先把原先收费的 Web 工作台以免费自托管 Docker 镜像的形式放出来，把终端、浏览器、Ghidra 和 BloodHound 集中在一处，可以在浏览器里实时看 agent 操作。适合做安全评估、红队演练的人员试用。要注意项目正处于语言迁移和形态过渡期，桌面端还没到，功能边界以现有 CLI 和 Web 工作台为准。

### 7. [Zaneris/passenger](https://github.com/Zaneris/passenger)
`C# · 总星 1,900 · 今日 +523`

基于 Avalonia 的跨平台 C#/.NET IDE，Windows、macOS、Linux 都能跑。功能堆得挺满：Roslyn 驱动的编辑器、自带调试器和 Hot Reload、CPU 与内存 profiler、Avalonia 和 WPF 的 XAML 工具，还有一个让编码 agent 调用这些能力的 MCP server；构建在 .NET 11 上，能读 C# 15。MIT 协议、无需账号和 license key、无遥测，适合不想为调试器、profiler 这类通常在付费 IDE 里才有的功能额外掏钱的 .NET 开发者。当前版本号 0.5.7，属于早期阶段，正式项目上先拿小工程试比较稳妥。

### 8. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
`Rust · 总星 14,826 · 今日 +1,040`

用 Rust 从零重写的 Minecraft 26.3 客户端，能直接打开现有存档、连现有的原版和 Horizon 服务器，生存、创造、硬核以及地形、生物、村民、红石都按原版来。适合想在不装一堆优化 mod 的情况下提升帧率、又不想离开原版生态的玩家。前提是你得自备一份 Minecraft: Java Edition；README 特别强调只从 playhorizon.dev 或本仓库 Releases 下载，其他来源不算 Horizon。项目还运营着官方 SMP（play.playhorizon.dev），用 Horizon 或任意 26.3 原版客户端都能进。

### 9. [jamwithai/production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course)
`Python · 总星 10,903 · 今日 +173`

一门动手为主的 RAG 课程，第一阶段带你做一个 arXiv 论文助手：自动抓论文、理解内容、回答研究问题。它的路线和常见教程不同——先打牢关键词搜索的基础，再叠向量做混合检索，README 把这称为“公司里的专业做法”而非 AI 优先的思路。适合想系统学 RAG、又不想只照着复制一段向量检索代码的 AI 工程学习者。课程以项目推进，跟着做才有收获。

### 10. [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)
`Python · 总星 3,366 · 今日 +6`

vLLM 在华为昇腾上的硬件插件，由社区维护，让 vLLM 的推理能力跑在昇腾 NPU 上。适合手上已有昇腾设备、想在本地做模型推理部署的团队和工程师。它是由社区维护的硬件插件，并非 vLLM 主体，遇到问题时用它的方式、支持的模型范围都要按插件自身的文档来核对。
