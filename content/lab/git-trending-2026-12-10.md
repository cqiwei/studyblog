---
title: "GitHub Trending 每日趋势 · 2026-12-10"
date: 2026-12-10T01:38:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今天的榜单几乎被"AI 代理"生态包揽——从给编码代理装上浏览器调试能力、记忆系统和上下文管理，到本地跑模型的开源引擎，再到红队自动化和外联自动化，代理正在从"能聊天"走向"能干活"。本地化和"跑在你自己的硬件/订阅上"是另一个明显信号，多个项目强调无需 Docker、无需终端、无需云端。

### 1. [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
`TypeScript · 总星 62,826 · 今日 +577`
Chrome 官方团队出品的 MCP 服务器和 CLI，让 Claude、Cursor、Copilot 等编码代理直接控制和检查实时 Chrome 浏览器。能用来录制性能 trace 并提取可操作的优化建议、分析网络请求、截图、检查控制台消息（带 source-mapped 堆栈），底层用 Puppeteer 做可靠自动化。适合做前端调试、性能分析和浏览器自动化的开发者，把它接入 AI 编码工作流就能让代理"看见"页面实际发生了什么。

### 2. [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
`Rust · 总星 14,452 · 今日 +1,585`
开源推理引擎，核心思路是把模型分散到 GPU、RAM 和 SSD 上运行，让普通 Mac 和 PC 也能跑大模型。支持 Apple Silicon、NVIDIA、AMD、Intel 以及纯 CPU，一键连接 Pi、OpenCode、Hermes、Codex 等代理。适合手头没有高端 GPU 但想在本地跑开源模型的开发者——提供 macOS、Windows、Linux 的安装包直接下载。

### 3. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
`Python · 总星 9,702 · 今日 +602`
开源的自主红队渗透测试代理，CLI 形式发布，目标是让代理自主完成攻击链路而非只跑 nmap 写报告。即将推出自托管 web 工作区，把终端、浏览器、Ghidra、BloodHound 集成在一个界面里，可以实时观看代理操作。适合红队和安全研究者使用；README 明确标注项目正在移植到 Rust 并开发桌面应用，web 工作区将作为免费 Docker 镜像发布。

### 4. [unslothai/unsloth](https://github.com/unslothai/unsloth)
`Python · 总星 82,777 · 今日 +344`
定位为"第一个运行和训练模型的桌面应用"，支持 GGUF、MLX、Qwen4、DeepSeek-V4.1、MiniMax-H3、Gemma 4、FLUX 等格式和模型。提供 Windows、macOS、Linux 原生桌面应用下载，也支持 Docker、Homebrew、Winget 等安装方式。适合想在本地跑或微调 LLM 和扩散模型、又不想折腾环境配置的开发者和研究者。

### 5. [hindsightai/hindsight](https://github.com/hindsightai/hindsight)
`Python · 总星 68,162 · 今日 +1,563`
Hindsight 是一个"会学习"的 AI 代理记忆系统，配套文档、集成指南、Cookbook、基准测试和论文（arXiv:2512.12818），同时提供 Hindsight Cloud 托管版本。客户端通过 PyPI（hindsight-client）和 NPM（@vectorize-io/hindsight-client）分发，MIT 许可证，有 Slack 社区。适合需要给 AI 代理加上长期记忆和经验学习能力的开发者集成使用。

### 6. [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
`TypeScript · 总星 83,721 · 今日 +470`
面向 Claude Code 和 Codex 的代理元框架（meta-harness），用来部署多代理群体、协调自主工作流和构建对话式 AI 系统。具备自适应记忆、自学习、联邦和向量 RAG 集成等能力，通过 `npx ruflo` 初始化后会把代理、hooks、记忆和 MCP 服务器注入项目。适合需要编排多个 AI 代理协同完成复杂任务的开发团队，MIT 许可证。

### 7. [mksglu/context-mode](https://github.com/mksglu/context-mode)
`JavaScript · 总星 35,307 · 今日 +175`
免费的本地插件，支持 11 种编码代理（Claude Code、Codex、Pi、Gemini CLI、Copilot CLI 等），核心作用是把工具输出排除在代理的上下文窗口之外，用沙箱和 SQLite FTS5 搜索来存储和检索，号称减少 99% 的上下文字节。所有数据留在本地，零遥测。适合上下文窗口经常被工具输出撑爆的编码代理用户；注意插件本身免费开源，但 Context Mode Gateway 是单独的托管服务，有自己的账户和订阅。

### 8. [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored)
`TypeScript · 总星 6,071 · 今日 +463`
一体化本地 AI 桌面工作室，把聊天、图像生成、视频生成和编码代理装在一个应用里。本地模式下全部跑在自己机器上，无需 Docker、终端或配置文件，装好选模型即用。适合想要开箱即用的本地 AI 工具包、不想折腾环境的普通用户和开发者；目前仅支持 Windows 和 Linux，AGPL v3 许可证。

### 9. [langbot-app/LangBot](https://github.com/langbot-app/LangBot)
`Python · 总星 20,460 · 今日 +387`
生产级的多平台智能机器人开发平台，能把 LLM 连接到 Slack、Discord、Telegram、微信（企业微信、公众号）、飞书、钉钉、QQ、Matrix 等几乎所有主流 IM。集成 ChatGPT、DeepSeek、Dify、n8n、Claude、Gemini、Ollama 等，支持 Agent 编排、知识库和插件系统。适合需要在多个 IM 渠道部署 AI 机器人的开发团队和企业，有插件市场和完整文档。

### 10. [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)
`Python · 总星 9,574 · 今日 +241`
开源外联平台（原名 Harvey），运行在你自己的 Claude 或 ChatGPT 订阅上，自动完成找目标公司、找决策者、验证邮箱、写个性化冷邮件、发送和处理回复的全流程。在本地运行，默认所有外发内容需人工批准才会发出。适合做 BD 和销售外联的小团队和独立开发者；0.5 版本起可直接在 Claude Code、Claude Desktop 和 Codex 中通过对话查看任务进展，即将推出托管版本。
