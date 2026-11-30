---
title: "GitHub Trending 每日趋势 · 2026-12-01"
date: 2026-12-01T01:36:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今日榜单上 AI agent 技能包与框架占据半壁江山，从安全研究、软件开发到图表绘制和信息检索，各类专用技能正在把通用编码助手变成领域专家；同时，让软件"Agent 原生化"的基础设施和低成本模型训练方案也持续受关注。

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
`Python · 总星 29,775 · 今日 +1,514`
这是一个面向 Claude Code 的技能包，内置 85 个技能、16 个斜杠命令和 681 个已披露报告模式，覆盖 24 个核心漏洞类别及企业身份与基础设施攻击矩阵。安装后让 Claude Code 像资深 bug 猎手或红队操作员一样工作，掌握攻击技术、链模板和 VRT 映射。适合安全研究人员、bug 猎人和红队操作员使用。README 明确提到已在授权红队和 bug 狩猎实战以及公开训练平台（DVWA、OWASP Juice Shop、Hacker101 等）中经过测试。

### 2. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 330,544 · 今日 +910`
这是一套面向编码代理的完整软件开发方法论，由可组合的技能和初始指令构成，确保代理按规范使用这些技能。支持 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot CLI 等十余种编码工具。适合想让 AI 编码助手遵循结构化开发流程的开发者和团队使用。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
`Python · 总星 68,675 · 今日 +724`
这个项目旨在让所有软件对 AI agent 原生化，通过生成 CLI 接口桥接 agent 与各类软件。提供 CLI-Hub 供浏览、安装和管理社区构建的 CLI，支持通过 PR 添加新 CLI，演示涵盖 CAD 构建、3D 场景、图表、游戏等场景。适合需要让 AI agent 操作各类桌面软件或服务的开发者和研究者使用。

### 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
`Python · 总星 73,563 · 今日 +683`
这是一个从零开始训练约 64M 参数小语言模型的极简开源项目，号称只需约 3 块钱成本和 2 小时训练时间，最小版本体积约为 GPT-3 的 1/2700。完整覆盖 MoE、数据清洗、预训练、SFT、LoRA、RLHF（DPO）、RLAIF（PPO/GRPO/CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全链路代码。适合想从底层理解大模型训练全过程的个人开发者和学习者，普通个人 GPU 即可复现。

### 5. [cursor/plugins](https://github.com/cursor/plugins)
`TypeScript · 总星 20,561 · 今日 +249`
这是 Cursor 编辑器的插件规范和官方插件仓库，每个插件是仓库根目录下的独立目录，带有自己的 `.cursor-plugin/plugin.json` manifest。目前已包含教学、持续学习、团队工作流（CI、代码审查、发布）、深度安全审查等插件。适合 Cursor 用户扩展编辑器能力，也适合插件开发者参考规范开发自己的插件。

### 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
`TypeScript · 总星 213,567 · 今日 +796`
这是一套面向 AI agent 的知识基础设施，提供搜索、抓取和访问 550+ 数据提供商的统一 API。支持三种使用方式：本地单二进制运行（Firecrawl Local，无需数据库或容器）、托管云服务（Firecrawl Cloud）和自托管完整服务器。适合需要为 AI agent 提供网页抓取、搜索和知识检索能力的开发者和团队。

### 7. [nginx/nginx](https://github.com/nginx/nginx)
`C · 总星 33,975 · 今日 +145`
这是 NGINX 开源官方仓库，提供世界最流行的 Web 服务器、高性能负载均衡器、反向代理、API 网关和内容缓存。采用简化的 BSD 类许可证，企业发行版和商业支持由 F5 提供。适合需要部署 Web 服务器、反向代理或 API 网关的运维和后端开发者；README 标注项目处于活跃稳定状态。

### 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
`C++ · 总星 13,263 · 今日 +144`
这是 Intel 开源的深度学习模型优化和部署工具包，支持计算机视觉、语音识别、生成式 AI、NLP 等多种任务的推理加速。提供 PyPI、NPM、Anaconda、brew 等多平台安装方式。适合需要在边缘设备或生产环境中优化和部署 AI 推理的开发者使用。

### 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
`HTML · 总星 76,046 · 今日 +685`
这是一个面向 AI 编码代理的图表绘制技能，能生成自包含的 HTML + SVG 文件，支持 52 种图表类型，按品牌风格输出，无阴影、无 Mermaid 糨糊。支持 Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid、Qoder、Pi 等多种工具。适合需要让 AI agent 生成高质量、可定制图表的开发者和内容创作者使用。

### 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
`Python · 总星 78,034 · 今日 +768`
这是一个 AI agent 技能，能在 Reddit、X、YouTube、HN、Polymarket 和网页上研究任何主题，然后综合出有依据的摘要。结果按点赞数、投票和真金白银（如 Polymarket 预测市场）排序而非编辑挑选。支持 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等 50+ agent 技能宿主，零配置即可运行。适合需要快速了解某个话题近 30 天动态的研究者、产品经理和内容创作者。
