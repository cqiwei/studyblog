---
title: "GitHub Trending 每日趋势 · 2026-11-29"
date: 2026-11-29T01:36:20+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今日榜单最突出的主题是"给 AI 编码 agent 装技能"——安全测试、图表绘制、话题研究等方向都出现了可直接插入 Claude Code、Cursor 等工具的技能包。与此同时，让软件本身变成 agent-native 的基础设施项目和从零训练小模型的教学项目也占据多席，整体围绕"扩展 agent 能力边界"展开。

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
`Python · 总星 26,997 · 今日 +1,372`
这是一个面向 Claude Code 的 bug hunting 技能包，装上后让 Claude Code 像一个资深安全研究员一样工作。它打包了 85 个技能、16 个 slash 命令和 681 个已披露漏洞报告模式，覆盖 24 个核心漏洞类别，还包含企业身份与基础设施攻击矩阵，支持 Burp MCP 集成。适合 bug bounty 猎人、红队操作员和安全研究员使用。README 明确提到该项目已在授权红队和 bug hunting 任务中经过实战检验，并在 DVWA、OWASP Juice Shop 等公开训练平台上测试过。

### 2. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 328,909 · 今日 +809`
这是一套面向编码 agent 的完整软件开发方法论，由可组合的技能和初始指令构成，确保 agent 按规范流程工作。它支持 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot CLI 等十余种主流编码工具，提供从基本工作流到异常处理的完整框架。适合想让 AI 编码 agent 更有章法、更可控的开发者和团队使用。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
`Python · 总星 67,376 · 今日 +561`
这个项目的目标是让所有软件变成 agent-native——通过为各类软件生成 CLI 接口，让 AI agent 能够直接操作它们。它提供 CLI-Hub 供社区浏览、安装和管理 CLI，并展示了 agent 用生成的 CLI 产出 CAD 构建、3D 场景、图表等实际成果的 demo。适合想让 AI agent 操控更多软件工具的开发者和研究者；社区开放贡献，可通过 PR 添加新的 CLI。

### 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
`Python · 总星 72,507 · 今日 +391`
这是一个从零开始训练约 64M 参数小语言模型的极简开源项目，号称约 3 块钱成本、2 小时即可完成训练。它覆盖了 MoE、数据清洗、预训练、SFT、LoRA、RLHF（DPO/PPO/GRPO/CISPO）、Tool Use、Agentic RL、模型蒸馏等完整训练链路代码，主线最小版本体积约为 GPT-3 的 1/2700。适合想亲手跑通大模型训练全流程的个人开发者和学习者，普通个人 GPU 即可复现。

### 5. [cursor/plugins](https://github.com/cursor/plugins)
`TypeScript · 总星 20,139 · 今日 +214`
这是 Cursor 的官方插件规范和插件集合，每个插件是仓库根目录下的独立目录，带有自己的 manifest 文件。目前已包含教学技能映射、持续学习记忆更新、团队 CI/代码审查工作流、深度安全审计（Thermos）等插件。适合 Cursor 用户直接使用，也适合想为 Cursor 生态开发插件的开发者参考规范。

### 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
`TypeScript · 总星 212,126 · 今日 +717`
这是一套面向 AI agent 的知识基础设施，提供搜索、抓取和访问 550+ 数据源的统一 API。它有三种使用方式：本地单二进制运行（无需数据库/队列/容器，可作为 MCP server 接入 agent）、云端托管服务、以及完全自托管部署，能将网站转为干净的 markdown 供 agent 消费。适合需要让 AI agent 获取网页内容和外部数据的开发者。

### 7. [nginx/nginx](https://github.com/nginx/nginx)
`C · 总星 33,733 · 今日 +131`
这是 NGINX 开源官方仓库，提供高性能 Web 服务器、负载均衡器、反向代理、API 网关和内容缓存功能。采用简化版 BSD 许可证，企业版和商业支持由 F5 提供。适合运维工程师、后端开发者和系统架构师使用。README 明确标注项目处于 Active 状态，已达到稳定可用并持续开发中。

### 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
`C++ · 总星 13,012 · 今日 +111`
这是 Intel 开源的深度学习推理优化与部署工具包，支持计算机视觉、语音识别、生成式 AI、大/小语言模型等多种任务的推理加速。它提供 PyPI、NPM、Anaconda、Homebrew 等多渠道安装方式，并包含文档、教程、基准测试和集成方案。适合需要在生产环境或边缘设备上优化和部署 AI 模型的开发者。

### 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
`HTML · 总星 74,822 · 今日 +499`
这是一个 AI agent 技能，能将图表绘制为自包含的 HTML + SVG 文件，支持 52 种图表类型，可按品牌风格定制。它明确标榜"No Mermaid slop"——不走 Mermaid 那种粗糙渲染路线，而是输出编辑级质量的图表。适配 Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid 等多种 agent 宿主。适合需要让 AI agent 生成高质量、可直接使用图表的开发者和内容创作者。

### 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
`Python · 总星 76,715 · 今日 +519`
这是一个 AI agent 技能，能跨 Reddit、X、YouTube、Hacker News、Polymarket 和整个 Web 研究任意主题，然后合成一份有依据的摘要。它的排序依据是点赞、投票和真金白银（如 Polymarket 预测市场）等真实信号，而非编辑筛选。README 提到零配置即可使用 Reddit、HN、Polymarket 和 GitHub 等数据源，支持 Claude Code 及 50+ 种 Agent Skills 宿主。适合需要快速了解某个话题近 30 天动态的研究者、产品经理和内容创作者。
