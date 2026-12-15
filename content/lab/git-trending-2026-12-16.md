---
title: "GitHub Trending 每日趋势 · 2026-12-16"
date: 2026-12-16T01:39:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今天日榜上最密集的一条线是“给编码 agent 配装备”：技能框架、上下文管理、方法论，几乎占据了榜单的一半。另一条线是用 Rust 重写成熟软件——从 Minecraft 到 Microsoft Teams 客户端，追求的是原生性能。剩下几个是垂直领域的基础设施：AI 视频渲染、金融 K 线模型，以及安全红队 agent。

### 1. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
`Python · 总星 15,398 · 今日 +1,689`

一个面向红队的自主渗透 agent，定位是在 CLI 里跑完整流程，而不是“跑个 nmap 再写份报告”。README 里提到自托管 Web 工作区即将以免费 Docker 镜像形式放出，把终端、浏览器、Ghidra 和 BloodHound 放在一个界面里，方便实时观察 agent 的操作。项目自述正在把所有代码移植到 Rust，同时在开发 Windows/Linux/macOS 桌面应用，也就是说当前形态仍在变动中。适合做安全研究、红队演练、想研究自动化攻击 agent 怎么落地的人。

### 2. [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
`TypeScript · 总星 106,283 · 今日 +3,188`

HeyGen 开源（Apache 2.0）的 AI 视频编辑器/渲染框架：写 HTML、CSS、JavaScript 和可寻址动画，输出确定性的 MP4，不依赖 React。它有三种用法：本地 CLI、从 Claude Code / Codex / Cursor 这类编码 agent 通过 skills 调用，或者作为托管式创作流程背后的渲染核心。适合想把“视频渲染”变成代码流水线一环的开发者，以及在 agent 里批量生成、改帧级细节的人。

### 3. [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
`Python · 总星 272,826 · 今日 +671`

Nous Research 做的自改进 agent，卖点是内置学习闭环：从使用经验里生成技能、在使用中改进、自己搜索过去的对话、跨会话积累对你的了解。它不绑定你的笔记本，可以跑在便宜 VPS、GPU 集群或近零成本的 serverless 上，通过 Telegram、Discord、Slack、WhatsApp、Signal 或 CLI 单网关接入；模型可用 `hermes model` 切换，README 明确说支持 Nous Portal、OpenRouter、OpenAI 和自建端点。适合想要一个长期在线、可自托管、不被单一模型锁定的个人 agent 的人。

### 4. [horizon-rust/horizon](https://github.com/horizon-rust/horizon)
`Rust · 总星 13,734 · 今日 +1,215`

用 Rust 从零重写的 Minecraft（README 写作 Minecraft 26.3），能直接打开现有存档、连 vanilla 或 Horizon 服务器、走 LAN 或邀请码分享世界。除了原版生存/创造/硬核，还提供自己的 mod 系统和光影包，以及 1,024 chunks 视距、HDR、手柄支持等原版没有的东西。前提是你得自备一份 Minecraft: Java Edition，且只应从 playhorizon.dev 或仓库 Releases 下载。适合对原版帧数或视距不满意、愿意尝鲜的老玩家。

### 5. [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)
`TypeScript · 总星 17,154 · 今日 +2,655`

跨平台成人内容聚合客户端，覆盖图集、视频、音声、小说和游戏资源，功能包括聚合搜索、排行榜、订阅追更和离线下载。README 说得很直白：内容来自第三方站点，项目本身不托管内容，仅限 18+ 且在所在地法律允许范围内使用。目前唯一推荐日常使用的是 Android 手机版，平板、iOS、Windows 属原型验证阶段，macOS 原生客户端还在开发，各端之间也没有自动同步——冲着“全平台成熟客户端”去的话需要对一下预期。

### 6. [obra/superpowers](https://github.com/obra/superpowers)
`Shell · 总星 338,339 · 今日 +589`

一套给编码 agent 用的软件开发方法论，由一组可组合的 skills 加初始指令构成，目的是让 agent 主动按这套流程走。README 的安装章节列了非常长的支持清单，从 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot CLI 到 OpenCode、Qwen Code、Kimi Code 等都有对应入口。适合已经在用这些 CLI agent、但觉得产出缺少章法、想加一层固定工作流的开发者。

### 7. [mksglu/context-mode](https://github.com/mksglu/context-mode)
`JavaScript · 总星 40,996 · 今日 +970`

免费本地插件，核心作用是把工具输出挡在编码 agent 的上下文窗口之外，改用沙箱和 SQLite FTS5 检索，README 称上下文中的字节数因此减少 99%。支持 11 个 agent（Claude Code、Codex、Pi、OpenCode、Gemini CLI、Copilot CLI 等），零遥测，数据留在本机，许可证是 ELv2；另有独立的付费托管服务 Gateway，做的是把同样思路扩展到整段对话。适合长会话经常被日志、构建输出塞满、又不想把代码数据传出去的人。

### 8. [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)
`Python · 总星 49,381 · 今日 +109`

面向金融 K 线（OHLCV）的开源基础模型，README 称是首个专为金融 candlestick 训练的基础模型，数据来自 45 个以上全球交易所。结构上是 decoder-only，先用专门的 tokenizer 把连续多维 K 线量化成分层离散 token，再在此基础上建模，针对的正是金融数据高噪声的特性。论文已被 AAAI 2026 接收，并放出了微调脚本，方便迁移到自己的任务。适合量化研究和金融时序建模的人拿来做实验基线，而不是直接当交易信号用。

### 9. [mattpocock/skills](https://github.com/mattpocock/skills)
`Shell · 总星 348,020 · 今日 +904`

作者从自己 `.agents` 目录里整理出来的日常 agent skills，主打“小而可组合、容易改”，明确与 GSD、BMAD、Spec-Kit 那类接管整个流程的方案划清界限——理由是流程一旦被包办，出问题就很难定位。README 强调这些 skills 与任何模型都能配合，安装有两种方式：插件自动更新，或用 skills.sh 把可编辑文件复制进项目手动维护；每个 agent 只能二选一，否则技能会重复两遍。适合有工程经验、想保留流程控制权、愿意直接改 skill 文件的开发者。

### 10. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
`Rust · 总星 1,658 · 今日 +616`

用 Rust 和 GPUI 写的原生 Microsoft Teams 聊天客户端，跑在 Windows、Linux 和 macOS 上，从 Releases 下载对应平台构建、用工作账号直接登录即可。README 说明它用的是和 Teams 网页版相同的 Web API，因此可以在公司租户里使用，但也意味着接口随时可能变；项目为非官方，与微软无关联。适合日常被 Electron 版 Teams 拖慢、只想有个轻量聊天窗口的人。
