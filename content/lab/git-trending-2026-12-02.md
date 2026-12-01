---
title: "GitHub Trending 每日趋势 · 2026-12-02"
date: 2026-12-02T01:36:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今日榜单被 AI Agent 技能生态强势占据——从安全研究、软件开发到图表绘制和信息检索，各类"技能包"正让编码代理变得更专业、更全能。与此同时，模型训练平民化和推理优化工具也持续受到关注，老牌基础设施项目依然稳健。

### 1. [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)
`Python · 总星 31,309 · 今日 +1,590`
这是给 Claude Code 用的技能包，装上后让 Claude 像资深 bug 猎手和红队操作员一样工作。包含 85 个技能、16 个斜杠命令和 681 个已披露报告模式，覆盖 24 个核心漏洞类别，还集成 Burp MCP。适合做渗透测试、bug bounty 和红队工作的安全研究人员。README 提到已在授权红队和 bug hunting 任务中经过实战检验，也在 DVWA、OWASP Juice Shop 等公开训练平台上测试过。

### 2. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 331,512 · 今日 +1,020`
这是一套面向编码代理的完整软件开发方法论，由可组合的技能和初始指令构成，确保代理按规范使用这些技能。支持 Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot CLI 等十多种编码工具。适合想让 AI 编码代理更系统化、更可靠地参与开发流程的工程师和团队。

### 3. [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)
`Python · 总星 69,293 · 今日 +617`
这个项目旨在让所有软件变成"Agent 原生"——为各类软件生成 CLI 接口，让 AI 代理能直接调用。提供 CLI-Hub 供浏览、安装和管理社区构建的 CLI，也欢迎贡献新的 CLI。适合想让 AI 代理操作 CAD、3D 建模、图表等桌面软件或服务的开发者和研究者。

### 4. [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
`Python · 总星 74,192 · 今日 +696`
这是一个从零开始训练超小语言模型（约 64M 参数）的开源项目，号称 3 块钱成本、2 小时即可完成训练。覆盖 MoE、数据清洗、预训练、SFT、LoRA、RLHF（DPO/PPO/GRPO）、Tool Use、模型蒸馏等完整训练链路。适合想从底层理解大模型训练全过程的个人开发者和学习者，普通个人 GPU 即可跑。

### 5. [cursor/plugins](https://github.com/cursor/plugins)
`TypeScript · 总星 20,792 · 今日 +231`
这是 Cursor 编辑器的官方插件规范和插件集合，每个插件是独立目录，带自己的 manifest。目前包含教学、持续学习、团队工作流、深度代码审查等多个插件。适合 Cursor 用户扩展编辑器能力，也适合想为 Cursor 生态开发插件的开发者参考规范。

### 6. [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
`TypeScript · 总星 214,299 · 今日 +814`
Firecrawl 是让 AI 代理更聪明的知识基础设施，连接代理到网络和 Alexandria 数据库。代理可以搜索、读取网页并执行操作，也能查询公司财报、法院记录、研究论文等结构化数据。提供本地版、云端版和自托管三种使用方式。适合需要让 AI 代理获取实时网络信息或专业数据的开发者。

### 7. [nginx/nginx](https://github.com/nginx/nginx)
`C · 总星 34,115 · 今日 +145`
这是 NGINX 的官方开源仓库，NGINX 是全球最流行的 Web 服务器，同时也是高性能负载均衡器、反向代理、API 网关和内容缓存。采用 BSD 类许可证，企业版由 F5 提供商业支持和培训。适合需要部署和管理 Web 服务器的运维工程师和后端开发者，README 标注项目处于活跃稳定状态。

### 8. [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)
`C++ · 总星 13,427 · 今日 +165`
OpenVINO 是开源的深度学习模型优化和部署工具包，支持计算机视觉、语音识别、生成式 AI、大语言模型等多种推理任务。提供 PyPI、NPM、Conda、Homebrew 等多平台安装方式。适合需要优化 AI 推理性能的开发者和部署工程师。

### 9. [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)
`HTML · 总星 76,989 · 今日 +893`
这是一个 AI 代理技能，能生成自包含的 HTML+SVG 图表文件，支持 52 种图表类型，可按品牌风格定制。强调无阴影、不用 Mermaid，输出干净专业的编辑级图表。支持 Claude Code、Codex、GitHub Copilot、Cursor 等多种代理。适合需要让 AI 代理生成高质量技术图表、架构图、流程图的开发者和内容创作者。

### 10. [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
`Python · 总星 78,761 · 今日 +754`
这是一个 AI 代理技能，能跨 Reddit、X、YouTube、Hacker News、Polymarket 和网页研究任意主题，然后综合生成有依据的摘要。README 称其按点赞、投票和真金白银（如 Polymarket）排序，而非编辑筛选。支持 Claude Code、Codex、Cursor、Copilot、Gemini CLI 等 50+ 代理宿主。适合需要快速了解某个话题近 30 天社区动态和趋势的研究者、产品经理和开发者。
