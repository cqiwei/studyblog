---
title: "GitHub Trending 每日趋势 · 2026-12-18"
date: 2026-12-18T01:35:24+08:00
draft: false
tags: ["GitHub", "开源", "趋势"]
description: "今日 GitHub 趋势 Top 10 仓库与用途点评"
---

今日榜单几乎被同一件事占满：给 AI 编码代理补上下文、装能力——插件清单、技能库、最佳实践、官方 SDK 技能，都是从「让代理少瞎猜」这个痛点切进去的。另一半则是老面孔式的基础设施与开发工具：Web 框架、安全扫描、编译器/IDE、驾驶辅助系统。热度上，代理周边项目拿走了大部分今日新增星，说明大家现在更愿意为「怎么用好模型」而不是「模型本身」点赞。

### 1. [openai/plugins](https://github.com/openai/plugins)
`JavaScript · 总星 10,997 · 今日 +1,238`
这是官方整理的 Codex 插件示例合集，每个插件放在 `plugins/<名称>/` 下，必须带 `.codex-plugin/plugin.json` 清单，可选搭配 `skills/`、`.mcp.json`、`agents/`、`commands/`、`hooks.json` 等目录和文件。仓库里给了 figma、notion、build-ios-apps、build-macos-apps、build-web-apps、expo、netlify、remotion 等较完整的例子，还说明了默认 marketplace 与 API key 登录用户使用的 `api_marketplace.json` 两套入口。适合想给 Codex 写插件、或想照抄一份标准目录结构的开发者当作参考实现；它本身是示例集合，不是开箱可用的产品。

### 2. [mattpocock/skills](https://github.com/mattpocock/skills)
`Shell · 总星 350,588 · 今日 +1,341`
作者把自己 `.agents` 目录里日常真用的代理技能公开了出来，主打「不是 vibe coding」：技能设计得小、易改、可组合，且声称适用于任何模型。README 明确对比了 GSD、BMAD、Spec-Kit 这类「接管整个流程」的方案，认为它们会拿走你的控制权、让流程中的问题更难排查。安装上支持 Claude Code、Codex、GitHub Copilot 的 CLI 与 VS Code 等，但要注意：插件版会自动更新，skills.sh 版是把可编辑文件拷进项目、需要手动更新，同一个代理只选一种装法，否则技能会重复一份。

### 3. [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
`HTML · 总星 72,225 · 今日 +1,270`
一份 Claude Code 的实践资料站，围绕从「vibe coding」走向「agentic engineering」，整理了 agents、commands、skills 的概念位置（比如子代理放在 `.claude/agents/*.md`）、编排工作流和技巧汇总，并标注了引用来源（含 Boris Cherny 的推文）。适合已经在用 Claude Code、想把目录约定和工作流理顺的团队与个人当手册翻。页面上带「updated with Claude Code」的更新时间徽章，属于持续维护型资料，但内容以社区整理为主，不是官方文档。

### 4. [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
`Python · 总星 5,820 · 今日 +242`
谷歌官方出的 Gemini API 技能库，用来给代理补上模型训练截止之后才有的 SDK 变化和最佳实践（README 举的例子是 thought signatures）。作者给出了评测结果：加入该技能后，代理按最佳实践生成正确 API 代码的比例在 Gemini 3 Flash 上为 87%、Gemini 3.1 Pro 上为 96%。适合正在用 Gemini API 搭应用的开发者，尤其是被过时示例代码坑过的人；它补的是 API 用法知识，不替代你自己的业务逻辑。

### 5. [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams)
`Rust · 总星 2,976 · 今日 +669`
一个用 Rust 写的原生 Microsoft Teams 客户端，界面基于 GPUI，支持 Windows、Linux、macOS，登录工作账号即可使用。适合嫌官方客户端吃内存、或想在 Linux 上有个像样 Teams 客户端的人。需要注意两点 README 里写明的事：它是非官方项目、与微软无关，走的是 Teams 网页版同一套 API，随时可能失效；macOS 版目前还没做公证，安装时可能遇到系统拦截。

### 6. [gofiber/fiber](https://github.com/gofiber/fiber)
`Go · 总星 40,901 · 今日 +388`
Go 语言的 Web 框架，灵感来自 Node 的 Express，底层跑在 Fasthttp 上，主打开发速度和性能。适合从 Node/Express 转过来、或想要一套熟悉路由风格写 HTTP 服务的 Go 开发者。README 说明需要 Go 1.26 及以上版本，从 v2 升级可以用 Fiber CLI 迁移，老项目升级前要先确认这条路径。

### 7. [commaai/openpilot](https://github.com/commaai/openpilot)
`Python · 总星 65,141 · 今日 +264`
comma.ai 的开源机器人操作系统，目前主要用途是升级车辆的驾驶辅助系统，宣称支持 325 种以上车型。实际在车上用需要四样东西：comma four 设备、通过设备里的自定义软件 URL 安装发行版、一辆受支持的车、以及连接用的车用线束。适合愿意折腾硬件的车主和自动驾驶/机器人方向的研究者；README 也提到可以跑在其他硬件上，但那条路不是即插即用，别指望零配置。

### 8. [aquasecurity/trivy](https://github.com/aquasecurity/trivy)
`Go · 总星 40,737 · 今日 +366`
综合型安全扫描器，把「扫什么」和「查什么」拆成 targets 和 scanners：目标包括容器镜像、文件系统、远程 Git 仓库、虚拟机镜像和 Kubernetes，能查 SBOM 与依赖、已知 CVE、IaC 配置问题、敏感信息与密钥、以及软件许可证。适合接进 CI 流水线或给 K8s 集群做例行体检的 DevOps 与安全同学。安装渠道覆盖主流发行方式，落地成本不高。

### 9. [Zaneris/passenger](https://github.com/Zaneris/passenger)
`C# · 总星 2,100 · 今日 +388`
面向 C# / .NET 的免费开源 IDE，Windows、macOS、Linux 都有，把「回退式调试」（从任意断点回溯、查看每行的值）、热重载、CPU 与内存分析、数据库查询编辑、XAML 实时预览、Godot/Aspire/容器调试都做进了本体，还开放给 AI 编码代理调用。README 强调这些功能通常是付费 IDE 或插件的卖点，这里是 MIT、无需账号和许可证、无遥测。适合想省订阅费的 .NET 开发者以及被调试体验卡住的人；不过当前版本号还是 0.5.7，属于早期阶段，上生产前建议先小范围试。

### 10. [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
`Python · 总星 18,876 · 今日 +1,432`
一个面向红队的自主渗透代理。你现在能装到的是最新 OSS 发行版，包含终端 CLI 和一套 Docker Compose stack；Rust 运行时只是可选的源码预览，原生桌面应用和自托管 Web 工作台都还没进当前安装包。README 预告了即将免费开源的 Web 工作台，会把终端、浏览器、Ghidra、BloodHound 放在同一个界面里、方便实时围观代理操作。适合做授权范围内安全测试的红队与安全研究员；注意它面向的是攻击性场景，README 自己也在开头调侃「又一个 AI 黑客」，别拿它当全自动一键渗透工具来期待。
