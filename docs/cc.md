# Claude Code、Codex 与 Google Antigravity

> “兵无常势，水无常形。” ——《孙子兵法》

在上一章中，我们系统梳理了 AI 编程工具的几大形态。如果说那是一张俯瞰全局的兵器谱，那么本章我们挑选其中三款最具代表性的工具，看看它们各自的哲学与打法。工具的形态和价格变得很快，本章的描述核实于 2026-12，具体功能与套餐请以各厂商官网为准。

它们就是：

* Claude Code：Anthropic 的编程 Agent，从终端起家，现在终端、IDE、桌面应用、Web 多个表面共用同一套引擎。它是笔者在工作中的主力工具。
* Codex：OpenAI 的编程 Agent，同样覆盖命令行、桌面、IDE 与云端，包含在 ChatGPT 订阅里。
* Google Antigravity：Google 的多代理开发平台，2026 年迭代到 2.0 形态（桌面应用 + CLI + IDE 扩展 + SDK）。因为笔者已经购买了 Google 的订阅，它是笔者家用的主力工具之一。

三款工具的共同点是：都出自模型厂商之手，模型与 Harness 一起调优；区别在于各自把“人机协作”放在哪个表面上、让 Agent 以什么方式干活。本章最后还会奉上一份使用 DeepSeek 模型驱动 Claude Code 的实用策略，权当证明“身体和大脑可以拆开”。


## Claude Code

### 产品定位

Claude Code 是 Anthropic 官方推出的 AI 编程代理。它从终端原生工具起家——静静躺在你的命令行（Shell）里，随时准备被唤醒——但到 2026 年底，它已经不再只是终端工具：终端、VS Code / JetBrains 等 IDE、桌面应用、Web，多个表面共用同一套引擎和配置。你在哪个表面顺手，就在哪个表面用它，项目规则、技能、子代理这些配置不用重复维护。

它的核心设计哲学没有变：“在你已经工作的地方与你相遇，使用你已经喜欢的工具。”它直接在本地项目里干活，像一个真正的人类极客一样，和你的各种底层脚本、Git 流水线、CI/CD 管道融为一体。

### 核心硬核能力

| 核心能力 | 工程视角的实际操作表现 |
| --- | --- |
| 全自动无感构建 | 你丢给它一个自然语言目标，它自己规划方案、编写代码、排查本地语法错误并确保跑通。 |
| 自愈式 Debug | 粘贴一段终端报错或直接指派一个 Bug，它会自动遍历代码库、定位根源并就地实施修复。 |
| 代码库导航 | 保持对全局项目结构的感知，随时解答诸如“这个过时接口在哪被隐式调用了”等宏观问题。 |
| 繁琐工程自动化 | 批量修复 Lint 问题、解决 Git 合并冲突（Merge Conflicts）、自动提炼 Release 日志。 |
| MCP 跨界连接 | 基于模型上下文协议（Model Context Protocol），它能连接外部工具与数据源，把读写文档、查工单这类事也纳入工作流。 |
| 子代理与多代理编排 | 可以派生 subagents 分头干活，也能用 agent teams、dynamic workflows 把几十个 Agent 编排起来并行推进；后台会话可以挂起、恢复、查看日志。 |
| 扩展机制 | hooks（在关键节点插入确定性检查）、skills（可复用的流程包）、plugins（把技能、子代理、命令、hooks、MCP 配置打包安装）。 |
| 安全与回滚 | 沙箱与权限模式（含 auto 模式）控制它能碰什么；checkpoint / rewind 可以把改动回退到之前的检查点。 |

### 安装与交互范式

官方推荐原生安装，不需要先装 Node.js，而且会自动更新（核实于 2026-12）：

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

也可以用 Homebrew / WinGet 等包管理器安装。npm 全局安装（`npm install -g @anthropic-ai/claude-code`）仍然可用，但那是备选路线，需要先装 Node.js（版本要求以官方文档为准）。如果你对 Node.js 和 npm 还不熟，可以先看附录的 [Node.js 与 npm](nodejs)——但注意，那是理解生态，不是使用 Claude Code 的前置条件。

装好之后，在项目根目录直接唤醒：

```bash
cd my-backend-project
claude
```

#### 交互式模式

终端里切入对话界面，你可以直接下达各类重构指令。IDE、桌面应用和 Web 表面则是同一引擎的不同外壳：适合在编辑器里边看边改、或者把任务挂到后台慢慢跑。长任务可以放到后台会话里，之后再回来查看、恢复或叫停，不必守着一个终端窗口。

#### 非交互式脚本模式

```bash
claude -p "深度分析当前项目的权限校验架构并输出一份 Markdown 安全文档"

```

#### 管道（Pipe）模式

这是让所有老派极客高呼过瘾的能力。它可以无缝嵌套进 Linux 的管道流中，实时过滤、提炼动态上下文：

```bash
# 分析最近的日志快照（注意：tail -f 永不结束，会导致 -p 模式挂起，需用 tail -n）
tail -n 200 app.log | claude -p "如果发现未知异常，立刻提炼堆栈信息并给出潜在的修复方案"

# 将历史报错直接喂入，进行全自动根本原因分析（RCA）
cat crash-error.log | claude -p "分析这些错误的根本原因，查查是不是跟我们的 Redis 连接池溢出有关"

```

> **⚠️ 注意：** `claude -p` 会读取 stdin 直到 EOF，`tail -f` 永不结束会导致命令挂死。流式监控请用 `tail -n` 截断或配合脚本定时采样。

### 几个关键机制

1. `CLAUDE.md` 与 `AGENTS.md`（数字入职指南）：在项目根目录维护规则文档，写清项目的古怪规矩、构建命令、绝对禁止触碰的红线，Claude Code 每次启动都会先读它。跨工具的通用规则文件是 `AGENTS.md`：项目里没有 `CLAUDE.md` 时，Claude Code 会直接读 `AGENTS.md`；两者都有时默认只读 `CLAUDE.md`，可以在 `CLAUDE.md` 里用 `@AGENTS.md` 把通用规则导入进来，避免维护两份。
2. 思考与推理强度：遇到复杂问题时，模型会先进行一段内部推理再动手，推理的深度可以调节。简单任务调低档省钱省时，难任务再上高档——这比调温度重要得多（道理见 API 一章）。
3. Auto-compact（上下文压缩）：会话变长、上下文窗口接近阈值时，工具层会把前文压缩成摘要，控制活跃 Token 占用。压缩必然丢细节，所以重要结论要沉淀成文件，而不是指望它全记得。
4. Hooks、Skills 与 Plugins：写在提示词里的规则只是“建议”，模型可能不听；hooks 是在工具调用前后插入的确定性检查，该拦的拦得住。skills 把可复用流程打包，plugins 再把技能、子代理、命令、hooks 和 MCP 配置打成一个可安装的包。
5. 子代理、团队与后台会话：subagents 分头处理子任务，agent teams 和 dynamic workflows 做更大规模的并行编排，后台会话让长任务脱离终端运行。并行度上去了，账单和审查负担也一起上去，用之前先想清楚预算和验收方式。
6. 沙箱、权限模式与回滚：沙箱和权限模式（含 auto 模式）决定它能执行什么命令、碰哪些文件、能不能联网；checkpoint / rewind 让改动可以回退。权限放得越开，越要把沙箱和回滚配好。

### 使用成本

Claude Code 推出了商业版固定月费计划，包含多个不同档位的套餐（具体价格经常调整，请以官网为准）。最高档套餐足够职业程序员日常一般强度使用，但如果需要重度使用，比如运行多轮循环辩论，恐怕还是会捉襟见肘。总而言之，Claude Code 非常好用，但比较贵。



## Codex

Codex 是 OpenAI 的编程 Agent，定位和 Claude Code 同属一类：模型厂商亲自下场，把自家模型和 Harness 一起调优。它覆盖命令行、桌面应用、IDE 和云端等多个表面，包含在 ChatGPT 订阅里（核实于 2026-12）。

三方放在一起看，差别主要不在“谁更聪明”——模型梯队每季度都在变——而在三件事上：

| | Claude Code | Codex | Google Antigravity |
| --- | --- | --- | --- |
| 出身 | Anthropic | OpenAI | Google |
| 主要表面 | 终端起家，扩展到 IDE / 桌面 / Web | 命令行 / 桌面 / IDE / 云端 | 桌面应用 + CLI + IDE 扩展 + SDK 的平台形态 |
| 计费 | 独立订阅档位 | 含在 ChatGPT 订阅里 | 含在 Google 的订阅体系里 |
| 风格 | 在你现有的工作环境里干活 | 同左，云端任务是其一翼 | 强调多代理调度与任务管理 |

具体功能、额度和价格变化很快，这里不逐项罗列，以各厂商官网为准。选型建议很朴素：你已经在为哪家的订阅付费，就先把那家的 Agent 用透；真要横向比较，就拿自己项目里的几个真实任务，分别跑一遍，比完成质量、耗时和账单，而不是看发布会。

## Google Antigravity

### 产品定位

如果说 Claude Code 是一位擅长白刃战的顶级刺客，那么 Google Antigravity 的野心是当指挥多代理协同作战的航空母舰。

它最初以 IDE 形态出现，到 2026 年已经迭代为 2.0 平台形态：桌面应用、CLI、IDE 扩展和 SDK 并存（核实于 2026-12）。Google 的几条 Agent 产品线也在向它收拢：个人版 Gemini CLI 已于 2026-06-18 停止服务、迁往 Antigravity CLI；早期的云端编程 Agent Jules 已转为只读，并将于 2026-12-31 关停，后继者同样是 Antigravity。也就是说，Google 侧现在就认这一个入口。

它的核心主张是：人类从“逐行写代码、AI 在侧边栏提建议”升级为“充当架构负责人，调度多个 Agent 并行开发”。多个 Agent 可以同时推进不同任务——一个修前端样式，一个改后端契约，一个补单元测试——人负责下达目标、审查产出、拍板合并。

### 怎么用它，取决于你在哪一层工作

* **桌面应用**：任务管理的主场，适合同时盯着多个 Agent 的进度，审查它们交上来的方案、diff 和验证结果。
* **CLI**：适合终端里的一次性任务和脚本化调用，接替了原来个人版 Gemini CLI 的位置。
* **IDE 扩展**：回到编辑器里边看边改，适合精细的局部调整。
* **SDK**：把它的 Agent 能力嵌进自己的程序里。

界面细节迭代很快，本书不逐项描写按钮和快捷键——那正是上一版书稿过期最快的地方。用的时候以官方文档和应用内引导为准；不变的是工作方式：目标下达给 Agent，产出以可审查的制品（方案、diff、测试结果）交回来，人做裁决。

### 与 Claude Code 的取舍

两者不是谁替代谁的关系。Claude Code 的长处是贴着你现有的终端、脚本和 Git 流水线干活，单兵纵深强；Antigravity 的长处是平台化的多代理调度，以及和 Google 订阅绑定的成本结构。笔者的实际用法是工作用 Claude Code、家里用 Antigravity，纯粹是订阅和习惯使然，不构成选型结论。



## 让 Claude Code 跑在 DeepSeek 引擎上

在上一章的未来趋势中，我们抛出了一个极具颠覆性的行业论断：“模型是流水的老兵，工具层的 Harness 才是铁打的营盘。”

为了向你以物理级的方式证明这个论点，我们要玩一把硬核的。Claude Code 官方虽然名义上绑定了 Anthropic 模型，但社区已验证可通过环境变量将请求路由到兼容层。DeepSeek 官方主推 OpenAI 兼容接口，而 Anthropic 兼容则需通过第三方代理（如 LiteLLM Proxy 或社区转发层）实现，或使用支持 Anthropic 格式透传的代理端点。

这意味着，我们可以通过环境变量，将 Claude Code 那个世界级、懂得如何深度操控终端和 Git 的聪明“身体（Harness）”，嫁接到价格更具优势的 DeepSeek 大脑上！但需注意：这属于非官方用法，兼容性可能随版本变化。

下面为你奉上整套配置流水线。

### 前置条件准备

1. 确保本地安装了 Node.js 18+ 环境。
2. 登录 [DeepSeek Platform](https://platform.deepseek.com/) 开发者后台，生成一枚全新的 `sk-` 格式 API Key，并确保账户内注入了充足的算力余额。

### 步骤一：全局安装 Claude Code

在你的宿主终端内执行安装命令（官方当前推荐原生脚本为首选，npm 为备选）：

```bash
# 官方推荐（首选）
curl -fsSL https://claude.ai/install.sh | bash

# 或 npm 方式（备选，需 Node.js 18+）
npm install -g @anthropic-ai/claude-code

```

### 步骤二：实施环境变量劫持

我们需要利用环境变量，在 Claude Code 发起网络请求的瞬间，将流量路由到兼容层中转服务器上，并指定模型名称。

> **⚠️ 重要声明：** `https://api.deepseek.com/anthropic` 并非 DeepSeek 官方稳定提供的 Anthropic 兼容端点，实际使用时需替换为你自建的 LiteLLM Proxy、Claude-to-OpenAI 转发代理或社区验证可用的兼容层地址。DeepSeek 官方 `https://api.deepseek.com` 主推 OpenAI 格式。下方示例以社区常见的兼容代理写法为示意，**请替换为实际可用的代理地址**，并使用 DeepSeek 官方存在的模型 ID（如 `deepseek-chat`、`deepseek-reasoner`）。

#### 🍏 macOS / Linux 用户（写入 Shell 配置文件）

打开你的 `~/.zshrc` 或 `~/.bashrc` 文件，将以下配置粘贴到最底部（**替换代理地址和模型为真实可用值**）：

```bash
# =====================================================================
# CLAUDE CODE + DEEPSEEK (via compatible proxy)
# 注意：ANTHROPIC_BASE_URL 需指向 Anthropic 兼容代理，而非 DeepSeek 官方直接端点
# =====================================================================
# 1. 劫持基础网关路由，指向兼容代理（示例地址，请替换为实际代理）
export ANTHROPIC_BASE_URL=https://your-compatible-proxy.example.com/anthropic

# 2. 注入你的 DeepSeek 密钥（由代理层转发）
export ANTHROPIC_AUTH_TOKEN="你的_DEEPSEEK_API_KEY_XXXXXXXX"

# 3. 模型映射（必须使用 DeepSeek 官方真实模型 ID，不支持 [1m] 后缀语法）
export ANTHROPIC_MODEL="deepseek-chat"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-chat"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-chat"

# 4. 将轻量子代理定向给性价比高的模型
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-chat"
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek-chat"

# 5. 放开 API 超时上限限制（如需）
export API_TIMEOUT_MS=600000

```

保存文件后，在终端执行 `source ~/.zshrc` 生效。

#### 🪟 Windows 用户（PowerShell 永久持久化）

```powershell
# 注意：请将 BASE_URL 替换为实际可用的 Anthropic 兼容代理地址
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://your-compatible-proxy.example.com/anthropic", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "你的_DEEPSEEK_API_KEY_XXXXXX", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_OPUS_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_SONNET_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_HAIKU_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("CLAUDE_CODE_SUBAGENT_MODEL", "deepseek-chat", "User")

```

配置完成后，重新打开一个干净的 PowerShell 窗口即可。

### 步骤三：见证奇迹的冷启动

现在，进入你的任意软件工程项目根目录下，直接敲下唤醒圣谕：

```bash
claude

```

此时，Claude Code 依然会像往常一样拉起控制台字符动画，初始化本地沙箱文件监控器。但从这一秒起，你在终端里下达的所有复杂多步代码改写任务，其背后真正提供算力支撑的，已经是性价比极高的 DeepSeek 大脑了！


## 换核运行的红线、痛点与代价反思

这种“偷天换日”虽然能帮你将开发 Token 账单显著降低，但也必须客观面对跨厂商兼容时产生的物理硬伤。在实践中，你需要特别注意并防范以下“地雷”：

1. 缺失原生的 Extended Thinking（扩展思考）功能：Claude Code 底层是针对 Claude 原生特有的 `thinking` 字段进行解析设计的。DeepSeek 即使通过兼容层接入，其思考推理链条也可能会被压缩或忽略，在面对超级复杂的系统长推理时，可能会发生偶发性的语义失联或“降智”。
2. 提示词缓存（Prompt Caching）的失效开销：Claude Code 极度依赖 Anthropic 官方的 `cache_control` 特性，以此来实现超长会话中对代码库全量常驻时的极速首字输出（TTFT）。换用第三方兼容接口后，如果该端点对缓存的管理不够完善，你可能会发现长对话中每一次按回车的等待时间开始拉长。
3. 回归原生的逃生通道：如果你在大规模高压重构时，发现 DeepSeek 的模型因为某些小众框架的闭源常识出现反复死循环，不要惊慌。
   * macOS/Linux（临时）：`unset ANTHROPIC_BASE_URL`（仅当前 Shell 生效，需同时从 `~/.zshrc` 删除持久化配置）。
   * macOS/Linux（永久）：从 `~/.zshrc` / `~/.bashrc` 中删除上述 `export` 行，执行 `source ~/.zshrc`。
   * Windows：执行 `[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", $null, "User")` 删除用户级变量，并从系统环境变量设置面板中移除其余相关变量，重启终端即可。Claude Code 会瞬间退回到官方服务器。

DeepSeek 虽然在极端复杂任务上能力不及 Claude 原生模型，但价格更具优势，是笔者在家使用的备用 AI 编程工具。当主力工具超出套餐限量时，使用 Claude Code + DeepSeek 顶上。


