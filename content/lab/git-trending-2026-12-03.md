---
title: "GitHub Trending 每日趋势 · 2026-12-03"
date: 2026-12-03T01:35:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今天榜单上“AI 代理技能”和“代理原生基础设施”是绝对主角——从安全红队、画图、调研到给编码代理一套完整方法论，技能包正在把通用大模型变成各领域的专业操作员；同时“让现有软件对代理可用”的工具层也在快速成型。

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
`Python · 总星 32,829 · 今日 +1,593`
这是给 Claude Code 用的安全测试技能包，装上后能让 Claude 像资深 bug-hunting 研究员或红队操作员一样工作。它内置 85 个技能、16 个斜杠命令、681 个已披露报告模式（覆盖 24 个核心漏洞类别），还附带企业身份与基础设施攻击矩阵、Burp MCP 集成和任务文件夹脚手架。适合安全研究员、bug bounty 猎人和红队操作员使用；README 明确提到已在授权红队和 bug-hunting 任务以及 DVWA、OWASP Juice Shop 等公开训练平台上经过实战测试。

### 2. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 331,226 · 今日 +975`
这是一套面向编码代理的技能框架和完整软件开发方法论，由可组合的技能和初始指令构成，确保代理按规范使用它们。它支持 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot CLI、Devin CLI 等十余种代理宿主，覆盖从启动到出错处理的完整工作流。适合想让 AI 编码代理更可靠、更有章法的开发者使用。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
`Python · 总星 69,830 · 今日 +578`
这个项目的目标是“让所有软件变成 Agent 原生”，提供 CLI-Hub 来浏览、安装和管理社区构建的 CLI 包装。装好后 AI 代理可以通过生成的 CLI 操控各类软件，产出 CAD 构建、3D 场景、图表、字幕等真实工件，也可以通过 PR 贡献自己的 CLI。适合想让 AI 代理直接驱动桌面软件或工具链的开发者和研究者。

### 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
`Python · 总星 74,730 · 今日 +557`
这是一个从 0 开始训练约 64M 超小语言模型的极简开源项目，号称约 3 块钱成本、2 小时即可在个人 GPU 上完成训练与复现。代码覆盖 MoE、数据清洗、预训练、SFT、LoRA、RLHF（DPO/PPO/GRPO/CISPO）、Tool Use、Agentic RL、自适应思考与模型蒸馏等全流程。适合想从底层理解大模型训练完整链路的学习者和研究者。

### 5. [cursor/plugins](https://github.com/cursor/plugins)
`TypeScript · 总星 21,018 · 今日 +232`
这是 Cursor 的插件规范和官方插件集合，每个插件是仓库根目录下独立目录，带自己的 manifest。目前已包含 Teaching（技能映射与学习回顾）、Continual Learning（增量记忆更新）、Cursor Team Kit（CI/代码审查/发布工作流）、Thermos（深度安全与正确性审计）等。适合 Cursor 用户以及想为 Cursor 生态开发插件的开发者。

### 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
`TypeScript · 总星 215,119 · 今日 +842`
这是让 AI 代理更聪明的“知识基础设施”，把代理连接到网络和 Alexandria 数据库。代理可以搜索、阅读网页并据此行动，也能在 Alexandria 中调用数据提供商获取公司财报、法庭记录、研究论文等源头数据；提供 Local（本地单二进制）、Cloud 和自托管三种使用方式。适合需要为 AI 代理接入高质量网络和文档数据的开发者；README 提供了无需注册和 API key 的试用入口。

### 7. [nginx/nginx](https://github.com/nginx/nginx)
`C · 总星 34,234 · 今日 +130`
这是 NGINX 官方开源仓库，提供世界最流行的 Web 服务器，同时也是高性能负载均衡器、反向代理、API 网关和内容缓存。采用 BSD 2-Clause 许可证，企业发行版和商业支持由 F5 提供。适合运维工程师、后端开发者和架构师使用；README 标注项目状态为 Active，已达到稳定可用状态并持续开发。

### 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
`C++ · 总星 13,569 · 今日 +157`
这是 OpenVINO 开源工具包，用于优化和部署深度学习推理。它能提升计算机视觉、语音识别、生成式 AI、大/小语言模型等任务的推理性能，支持 PyPI、NPM、Anaconda、brew 等多种安装渠道。适合需要在边缘或服务器上部署和优化 AI 推理的开发者和工程师。

### 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
`HTML · 总星 77,717 · 今日 +807`
这是面向 Claude Code、Codex、GitHub Copilot、Cursor、Factory Droid、Qoder、Pi 等代理的图表设计技能。它让代理生成自包含的 HTML + SVG 图表文件，支持 54 种图表类型，可定制品牌风格，明确不走 Mermaid 路线。适合需要让 AI 代理产出高质量、可嵌入文档图表的开发者和内容创作者。

### 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
`Python · 总星 79,415 · 今日 +691`
这是一个 AI 代理技能，能跨 Reddit、X、YouTube、HN、Polymarket 和网络研究任意主题，然后合成有依据的摘要。它按点赞、投票和真金白银（如 Polymarket 预测市场）等信号对内容打分，而非编辑挑选；零配置，Reddit、HN、Polymarket、GitHub 开箱即用。适合需要快速了解某主题近期社区动态和趋势的研究者、产品经理和内容创作者。
