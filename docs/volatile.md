# 易变信息表（2026-12 版）

> “逝者如斯夫，不舍昼夜。”——《论语·子罕》

这一页是全书的“保质期标签”。

正文讲的是方法：上下文、宪法、规划、测试、审查、成本、底座、环路。方法变得慢。这一页放的是变得快的东西：模型名、工具名、归属、计费模式、协议版本。它们几个月就会过期，所以集中放在这里，正文只讲梯队和原理，具体名字指向这一页。

**核实日期：2026-12-13。本页内容以各厂商官网为准，计划每季度更新一次。** 如果你读到这一页时已经过了 2027 年 3 月，请先假定下面的名字和价格已经变了，再去官网核对。

## 模型梯队（2026-12）

1M token 上下文已经是各家标配，不再是某一家的独家卖点。选型先看梯队，再看具体型号：

| 梯队 | 代表模型（2026-12） | 典型用途 |
| --- | --- | --- |
| 旗舰 | Claude Fable 5.2、GPT-6.2 Astra、Gemini 4 Carbon | 最难的任务、长程 Agent、关键审查 |
| 主力 | Claude Opus 5.5、GPT-6.2 Sol、Gemini 4 Neon | 日常开发的主力模型 |
| 快速 | Claude Sonnet 5.5 / Haiku 5.5、Gemini 4 Hydrogen | 高频小任务、子 Agent、批量处理 |
| 性价比 API | DeepSeek `deepseek-flash`（DeepSeek-V4.1-Flash）、`deepseek-v4-pro`（DeepSeek-V4-Pro） | 大批量调用、成本敏感的流水线 |
| 开源权重 | Kimi、Qwen、GLM、DeepSeek 等系列 | 自建部署、隐私敏感、本地运行 |

DeepSeek API 参考价（2026-12 核实，实行高峰/低谷计价，低谷价为高峰价的一半；单位：美元 / 每百万 token）：

| 模型 ID | 输入（低谷–高峰） | 输出（低谷–高峰） |
| --- | --- | --- |
| `deepseek-flash` | 0.15–0.30 | 0.60–1.20 |
| `deepseek-v4-pro` | 0.66–1.32 | 1.98–3.96 |

价格是全书最易变的信息，以上只作量级参考，下单前以官网定价页为准。怎么比价才不被单价误导，见《评测》一章的 cost per solved task。

## 工具名与归属（2026-12）

2026 年是工具改名与收购的大年。书中正文若出现旧名，对照下表：

| 旧名 / 变化 | 现状（2026-12） | 时间 |
| --- | --- | --- |
| Cursor | 改名为 Grok Build（SpaceX/xAI 收购 Anysphere 后）；旧 Pro 套餐不再对新用户开放，第三方模型另行计费 | 2026-11-30 |
| Windsurf | 改名为 Devin Desktop（Cognition 旗下）；Cascade 降为 legacy | 2026-06-02 |
| Gemini CLI（个人版） | 停止服务，迁到 Antigravity CLI；企业/API-key 场景仍保留 | 2026-06-18 |
| Jules | 已只读，关停，后继为 Antigravity | 2026-12-31 关停 |
| Antigravity | 已迭代到 2.0：桌面应用 + IDE + CLI + SDK 的平台形态 | 2026-05-19 |

当前主要工具的一行定位（2026-12）：

- **Claude Code**：Anthropic 的编程 Agent，终端起家，现覆盖桌面、IDE、Web 与后台会话。
- **Codex**：OpenAI 的编程 Agent，覆盖终端、桌面与云端执行。
- **GitHub Copilot**：GitHub 的编程助手，IDE 内嵌与云端 Agent 并行，计费已转 token 化的 AI Credits。
- **Antigravity**：Google 的多 Agent 平台（见上表）。
- **Grok Build / Devin Desktop**：原 Cursor / Windsurf 的新形态（见上表）。
- **OpenCode、Pi**：开源、模型无关的 harness，自带 API key（BYOK）接任意模型。
- **Amp**：云端 Agent 形态，强调模型路由与团队协作。

## 计费模式

名字会变，计费模式就这么几种，认清模式比记住价格重要：

- **订阅额度**：月费换固定用量窗口（按周或按数小时重置），超了等重置或降速。
- **Credits**：订阅或预付换成 credits，按实际 token 消耗折算扣减，模型越强扣得越快。
- **API 按量**：按输入/输出 token 分别计价，缓存命中通常另有低价；适合自建流水线。
- **BYOK**（bring your own key）：工具本身免费或低价，模型费用走你自己的 API 账单；开源 harness 多为此模式。
- **峰谷价**：同一模型高峰时段贵、低谷时段便宜（见上表 DeepSeek），批量任务可以挪到低谷跑。

## 协议与标准版本

- **MCP**（Model Context Protocol）：现行规范为 **2026-07-28 版**——协议无状态化（去掉 initialize 握手与 session）、新增 `server/discover`、Tasks 移出核心成为扩展、Roots/Sampling/Logging 被弃用。治理已从 Anthropic 转到 Linux 基金会旗下的 Agentic AI Foundation（2025-12 捐赠）。
- **Agent Skills**：已成为开放标准，2026-10-22 加入 Agentic AI Foundation。
- **AGENTS.md**：跨工具的项目规则文件格式，由 Agentic AI Foundation 托管；主流工具已普遍支持读取。
- **A2A**（Agent-to-Agent）：Agent 之间通信的协议，2026 年发布 1.0 版，后加入 Agentic AI Foundation。
- **Agent Plugins**：把 Skills 与 MCP 服务器打包分发的格式，2026 年底出现，仍在演进中。

## 退役清单

照着旧教程做会直接报错的，集中记在这里：

| 已退役 | 退役时间 | 替代 |
| --- | --- | --- |
| DeepSeek 模型 ID `deepseek-chat`、`deepseek-reasoner` | 2026-07-24 | `deepseek-flash` / `deepseek-v4-pro`，用 thinking 模式开关区分推理与否 |
| `.cursorrules` 单文件规则 | 已标 Legacy | 跨工具用 `AGENTS.md`；工具专属规则放各自目录（如 `.cursor/rules/*.mdc`、`CLAUDE.md`） |
| Gemini CLI 个人版 | 2026-06-18 | Antigravity CLI |
| Jules | 2026-12-31 关停 | Antigravity |

---

*本页核实于 2026-12-13，计划每季度更新。发现名字、价格或版本对不上时，先信官网，再回来改这一页——这正是它存在的意义：让过期只过期一页。*
