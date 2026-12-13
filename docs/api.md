# AI API

> “君子生非异也，善假于物也。” ——荀子《劝学》

> 本章涉及的模型、价格与接口细节核实于 2026-12。模型 ID 与价格换代很快，以各厂商官方文档为准；易变信息汇总见附录《易变信息表》。

大多数 AI 平台不仅提供方便的网页端应用（如 ChatGPT、Claude Web），通常还会提供 **API 接口**，允许开发者通过代码来调用大模型。当前市面上所有主流的 AI 编程工具（如 Grok Build（原 Cursor，2026-11-30 改名）、Devin Desktop（原 Windsurf，2026-06-02 改名）、Cline 或 Aider），其底层的魔法其实都是调用这些 API 接口，然后把复杂的操作流程封装起来。

理解并掌握 AI API，不仅能让你看透这些顶尖编程工具的底层逻辑，更能让你将 AI 功能无缝嵌入到自己的程序中，从而创建出专属的 AI 工具。本章将带你由浅入深，从核心概念、高级进阶魔法，再到最新的全球 API 生态布局与实战代码，完成全方位的兵器谱扫盲。



## AI API 的核心概念模型

虽然不同大模型厂商的 SDK（软件开发工具包）命名各有千秋，但它们底层的 HTTP 协议和数据结构几乎是完全相通的。理解以下核心概念，你就能在任意厂商的 API 之间无缝切换。

### 消息角色（Messages & Roles）

API 交互通常采用**对话历史数组**的形式。数组中的每一条消息都包含一个 `role`（角色）和 `content`（内容）：

* **`system`（系统角色）**：AI 的“灵魂与面具”。在这里定义 AI 的身份、规则、限制条件和输出格式。一旦设定，AI 在整个对话中都会严格遵守。
* **`user`（用户角色）**：人类输入的具体指令或当前的上下文数据。
* **`assistant`（助手角色）**：AI 之前做出的回复。如果需要让 AI 记住之前的对话，必须将历史的 `assistant` 消息连同 `user` 消息一起发回去。

### 超参数（Hyperparameters）

* **`temperature`（温度值）与推理强度（effort）是两回事**，这是近两年最容易踩的坑：
  * 温度控制输出的随机性。老一代非推理模型里，写代码、抽数据时把温度设到 `0.0`–`0.2` 是常规做法；但温度设成 0 也不保证每次输出一字不差，它只是更“稳”，不是确定性开关。
  * 现在的主力模型大多是推理模型，真正决定它“想多深、烧多少 token”的，是推理强度档位——各家叫法不同（effort、thinking、reasoning_effort 等），一般分低/中/高几档。有些模型在开启思考模式时，温度等采样参数会被直接忽略，调了也白调（DeepSeek 现行模型就是如此，见本章后文）。
  * 实际调参顺序建议是：先选模型梯队，再调推理强度，最后才轮到温度。简单任务用低档省钱省时，难任务再上高档；具体参数名和取值范围以各厂商官方文档为准。
* **`max_tokens`**：限制模型单次回复的最大 Token 数量（防范 AI 产生幻觉、陷入死循环无限吐字，从而保护你的钱包）。注意推理模型的思考 token 通常也算在输出里，限得太死会把答案本身截断。
* **`stream`（流式传输）**：设为 `true` 后，API 将像打字机一样逐字返回数据（Server-Sent Events），而非等待全部生成完毕才一次性返回。这在构建交互式终端或聊天界面时能极大地改善用户体验。


## AI 工具幕后的“两大魔法”

在编写简单的聊天工具时，普通的文本对话 API 就足够了。但在构建高级 AI 开发工具（如 AI Agent、代码自动重构与重写脚本）时，必须引入两个更高级的 API 特性：**结构化输出（Structured Outputs）** 与 **工具调用（Tool Use / Function Calling）**。

### 结构化输出 (Structured Outputs)

普通的文本输出就像野马脱缰，AI 的回答可能会夹带很多解释性的废话（例如：“好的，为您生成的代码如下...`[代码]`...希望对您有帮助！”）。如果我们的自动化脚本想要精准解析 AI 的返回并自动修改文件，这简直是灾难。

**结构化输出（JSON Mode）** 强制要求 AI 必须返回符合特定 JSON Schema（结构定义）的纯 JSON 格式数据。例如，你可以定义一个 JSON Schema，要求 AI 必须以如下格式返回代码修改计划：

```json
{
  "filePath": "src/index.js",
  "action": "replace",
  "targetContent": "const count = 0;",
  "replacementContent": "const count = state.count;"
}

```

此时，你的本地代码解析器就可以闭着眼睛解析这段 JSON，在零人工干预的情况下精准地将原有代码替换掉。

> **如何开启 JSON Mode：** 不同厂商实现方式不同。OpenAI 需在请求中设置 `response_format={"type":"json_schema","json_schema":{...}}` 或 `{"type":"json_object"}`；Anthropic 可通过 Tool Use 返回结构化数据或在新版 SDK 中设置结构化输出；Google Gemini 需在 `GenerateContentConfig` 中配置 `response_mime_type="application/json"` 和 `response_schema`。否则仅描述期望格式，大模型仍可能输出解释性废话。

### 工具调用 (Tool Use / Function Calling)

这是智能体（Agent）的核心灵魂，也是 Cline、Devin Desktop（原 Windsurf）等工具能够“自主操控电脑”的底层原理。

在普通的 API 调用中，大模型只是一个“纸上谈兵”的大脑，它能写出运行终端的命令，但自己无法执行。而通过 **Tool Use**，可以实现由 AI 决策、程序跑腿的闭环自动化：

1. **开发者“赋能”**：你在调用 API 时，在参数中向 AI 声明：“亲爱的模型，我这里有两个本地工具供你调度：一个是 `read_file(path)`，一个是 `run_command(cmd)`。我把它们的参数格式和用途都解释给你听。”
2. **AI“做决定”**：AI 读完后，发现你的要求是“帮我把当前目录下所有 `.js` 文件的第一行加上版权声明”。AI 分析后认为需要先读取文件，于是它**不返回普通文本**，而是返回一个特殊的“调用申请”：*“我想调用 `run_command` 工具，参数是 `ls`。”*
3. **人类/程序“代为跑腿”**：你的本地包装程序截获了这个“调用申请”，在你的电脑上安全地运行了 `ls` 命令，捕获了输出（比如得到了 `index.js` 和 `utils.js`），然后**将运行结果作为特定角色的 tool 消息返还给 AI**（OpenAI 需用 `role: "tool"` + `tool_call_id`，Anthropic 需在 `user` 消息中放入 `tool_result` 内容块，Google 需用 `role: "tool"` 的 `functionResponse`）。
4. **AI“继续决策”**：AI 拿到了运行结果，接着发起下一次调用申请（比如调用 `read_file` 读取 `index.js`），循环往复，直到最终完成任务。

```mermaid
sequenceDiagram
    participant App as 你的本地程序 (如 Cline)
    participant AI as 大模型 API (如 Claude/Gemini)
    
    Note over App, AI: 1. App 调用 API，声明自己拥有的工具列表
    App->>AI: 发送请求 + 工具列表 ("read_file", "run_command")
    Note over AI: 2. AI 思考后发现需要读取文件列表
    AI-->>App: 返回特殊的工具调用请求: Call "run_command" with "dir"
    Note over App: 3. App 在本地终端默默替 AI 运行 "dir"
    App->>App: 执行本地系统命令，获取文件列表
    Note over App, AI: 4. App 将执行结果作为上下文返还给 AI
    App->>AI: 传入命令输出结果 ("index.js", "app.js")
    Note over AI: 5. AI 根据结果继续下一步（如请求修改 index.js）
    AI-->>App: 返回下一次工具调用或最终答复

```


## 全球 AI API 提供商

先把丑话说在前面：这一节的具体型号和价格，核实于 2026-12，几个月后大概率又换了一茬。所以请把注意力放在**梯队和选型方法**上，具体名字只当带日期的例子看，用之前去官方文档核一遍现行 ID 和价格。

按梯队分，现在大致是四层：**旗舰**（最强、最贵，啃硬骨头）、**主力**（日常编码的默认选择）、**快速/轻量**（便宜、快，干杂活）、**开源权重**（可自建、可本地跑，隐私和成本自己说了算）。1M 级别的上下文窗口到 2026 年底已经是各家标配，不再是某一家的独家卖点；窗口大也不等于可以把整个项目无脑塞进去，上下文管理该怎么做，后面《上下文》一章会讲。

### 旗舰与主力梯队：谁的代码能力最强？

在编程逻辑推理、复杂系统重构与 Agentic 工作流中，**Anthropic（Claude）**、**OpenAI** 与 **Google（Gemini）** 仍在第一梯队。2026-12 的现行型号举例：Claude 一侧有 Fable 5.2、Opus 5.5、Sonnet 5.5，OpenAI 一侧有 GPT-6.2 Astra / Sol，Google 一侧有 Gemini 4 系列（Carbon / Neon / Hydrogen）。这些名字请按“例子”理解，不要抄进自己的代码里当常量——API 里的模型 ID 以官方文档为准。

* **Anthropic（Claude）**：在代码生成、重构和 Bug 修复上口碑一直靠前，是很多 AI 编程工具的默认后端。定价偏中高端，但提示缓存的折扣能把长会话的输入成本压下来不少。
* **OpenAI**：产品线最完整，从轻量档到旗舰推理档都有，接口规范也是事实上的行业标准（很多厂商直接提供 OpenAI 兼容格式，DeepSeek 就是）。定价同样在中高档。
* **Google（Gemini）**：性价比和免费额度相对慷慨，适合独立开发者打样；长上下文曾经是它的招牌，现在各家都有，选它更多是看价格、速度和你已有的订阅。

### 性价比与开源权重梯队

* **DeepSeek**：性价比路线的代表，现行两个 API 模型是 `deepseek-flash`（DeepSeek-V4.1-Flash，有视觉）和 `deepseek-v4-pro`（DeepSeek-V4-Pro，纯文本），细节和计价见本章后面的实战一节。提醒一句：它家旧的 `deepseek-chat` / `deepseek-reasoner` 两个 ID 已于 2026-07-24 退役，网上很多老教程还在用，照抄会直接报错。
* **开源权重一派**：Kimi、Qwen（通义千问）、GLM（智谱）等国产模型，以及 Llama 等开源系列，权重可以下载自建。适合对数据出域敏感、想在本地或自有服务器上跑、或者想把推理成本握在自己手里的场景。代价是你要自己管 GPU、推理框架和升级。它们大多也提供托管 API，不想自建可以直接调。
* **国内云厂商托管**：阿里云、百度、字节跳动等本土平台在中文语境、国内网络稳定性和数据合规上有天然优势，价格竞争也激烈。

### 特定场景与企业合规梯队

* **区域合规**：Mistral AI 等欧洲厂商的数据存储在欧盟境内，是需要过 GDPR 隐私审计的跨国项目的常见选择。
* **企业级托管**：AWS Bedrock、Azure 等云平台聚合调用各家模型，有平台溢价，但能提供 VPC 私有网络、SLA 保障，并承诺企业数据不被拿去训练公开模型。

选型方法比名单重要：先用主力档把任务跑通，量出单次任务成本（见本章最后的工程建议），再决定哪些环节降到快速档、哪些环节升到旗舰档。名单每季度变，这个方法不变。



## 四大主流 AI API 调用实战

下面针对四家代表厂商，给出干净、开箱即用的代码示例。SDK 语法相对稳定，**模型 ID 却换得很快**：示例里除 DeepSeek 外都用占位写法，填入时请以各厂商官方文档的现行 ID 为准（本章核实于 2026-12）。

### OpenAI (标准调用)

#### 🐍 Python 示例

首先安装 SDK：`pip install openai`

```python
import os
from openai import OpenAI

# 默认会自动读取环境变量 OPENAI_API_KEY
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-6.2-sol",  # 2026-12 的主力档；ID 会换代，以官方文档为准
    messages=[
        {"role": "system", "content": "你是一位精通算法的资深教练。"},
        {"role": "user", "content": "请用一行 Python 代码实现斐波那契数列的前 N 项生成。"}
    ]
)

print(response.choices[0].message.content)

```

#### 🟢 Node.js 示例

首先安装 SDK：`npm install openai`

```javascript
import OpenAI from "openai";

const openai = new OpenAI();

const response = await openai.chat.completions.create({
  model: "gpt-6.2-sol", // 2026-12 的主力档；ID 会换代，以官方文档为准
  messages: [
    { role: "system", content: "你是一位精通算法的资深教练。" },
    { role: "user", content: "请用一行 Python 代码实现斐波那契数列的前 N 项生成。" }
  ],
});

console.log(response.choices[0].message.content);

```
> **注意：** 上述 Node.js 示例使用了顶层 `await`，需在 `package.json` 中设置 `"type": "module"` 或使用 `.mjs` 扩展名，或包裹在 `(async () => { ... })()` 异步函数中。

---

### Anthropic Claude (System 参数置顶规范)

#### 🐍 Python 示例

安装 SDK：`pip install anthropic`

```python
import os
from anthropic import Anthropic

client = Anthropic() # 默认读取 ANTHROPIC_API_KEY

message = client.messages.create(
    model="claude-sonnet-5-5",  # 2026-12 的主力档；ID 会换代，以官方文档为准
    max_tokens=2048,
    system="你是一位严苛的软件安全审计专家。",
    messages=[
        {"role": "user", "content": "分析以下代码是否存在 SQL 注入风险：\n\n`db.execute('SELECT * FROM users WHERE name = ' + user_input)`"}
    ]
)

print(message.content[0].text)

```


### Google Gemini

使用 `google-genai` SDK，语法与其它厂商大同小异。

#### 🐍 Python 示例

安装 SDK：`pip install google-genai`

```python
import os
from google import genai
from google.genai import types

# 默认读取 GEMINI_API_KEY 环境变量
client = genai.Client()

response = client.models.generate_content(
    model='gemini-4-neon',  # 2026-12 的主力档；ID 会换代，以官方文档为准
    contents='如何使用 Docker 快速部署一个 PostgreSQL 数据库？',
    config=types.GenerateContentConfig(
        system_instruction="你是一位经验丰富的云计算运维专家。",
    ),
)

print(response.text)

```


### DeepSeek（OpenAI 兼容格式与思维链提取）

DeepSeek 官方同时提供 OpenAI 格式（`https://api.deepseek.com`，含 Responses API）和 Anthropic 格式（`https://api.deepseek.com/anthropic`）两种端点，下面用最常见的 OpenAI 格式演示。

先说一个大坑：**`deepseek-chat` 和 `deepseek-reasoner` 这两个旧 ID 已于 2026-07-24 退役，不可再用。**现行只有两个模型（核实于 2026-12）：

| 模型 ID | 对应模型 | 视觉 | 上下文 | 最大输出 |
| --- | --- | --- | --- | --- |
| `deepseek-flash` | DeepSeek-V4.1-Flash-1017 | 有 | 1M | 384K |
| `deepseek-v4-pro` | DeepSeek-V4-Pro-0813 | 无（纯文本） | 1M | 384K |

两个模型都支持 thinking（思考）与 non-thinking 两种模式，thinking 默认开启；推理强度用 `reasoning_effort` 调，取 `low` / `high`（默认）/ `max`。thinking 模式下 `temperature` 等采样参数会被忽略——这正是前面说“温度与推理强度是两回事”的活例子。思维链在返回的 `reasoning_content` 字段里，thinking token 按输出价格计费。开关 thinking 的具体参数写法以官方文档为准。

计价（USD / 每 1M token，核实于 2026-12）实行高峰/低谷双价，高峰为工作日 01:00–04:00、06:00–10:00（UTC），低谷价恰好是高峰的一半：

| 模型 | 输入（缓存未命中）高峰/低谷 | 输入（缓存命中）高峰/低谷 | 输出 高峰/低谷 |
| --- | --- | --- | --- |
| `deepseek-flash` | 0.30 / 0.15 | 0.006 / 0.003 | 1.20 / 0.60 |
| `deepseek-v4-pro` | 1.32 / 0.66 | 0.044 / 0.022 | 3.96 / 1.98 |

也就是说，非高峰时段跑批处理、且请求前缀稳定能吃到缓存命中时，成本可以压得非常低；反过来，高峰时段开着高推理强度长篇大论，账单也会涨得很快。

#### 🐍 Python 示例（复用 OpenAI SDK）

```python
import os
from openai import OpenAI

# 指向 DeepSeek 官方端点（OpenAI 兼容格式）
client = OpenAI(
    base_url="https://api.deepseek.com",
    api_key=os.environ.get("DEEPSEEK_API_KEY")
)

response = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system", "content": "你是一位极致精简的极客导师，不吐废话。"},
        {"role": "user", "content": "解释什么是 '闭包' (Closure)，限两句话。"}
    ]
)

print(response.choices[0].message.content)

```

#### 🧠 思维链（reasoning_content）的获取

thinking 模式下（默认开启），除了最终答案，还可以从 `reasoning_content` 拿到模型的思考过程。难任务可以换成 `deepseek-v4-pro` 并把 `reasoning_effort` 提到 `max`（参数写法以官方文档为准）：

```python
response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[
        {"role": "user", "content": "证明：当 n 为正整数时，n^3 - n 必定能被 6 整除。"}
    ]
)

# 提取并打印思维链（思考过程）
print("=== 思考过程 ===")
print(response.choices[0].message.reasoning_content)

# 提取并打印最终答案
print("\n=== 最终答案 ===")
print(response.choices[0].message.content)

```

在笔者写这本书的过程中，DeepSeek 的价格明显低于海外同梯队模型，成为了笔者使用的主力模型。本书后续的示例，主要都基于 DeepSeek 模型来构建。

## 工程落地建议

1. **不要只看单价，要看“单次任务成本（Cost per Task）”**：低阶廉价模型不一定是最终最省钱的。如果一个极便宜的模型由于能力不足，需要重复请求 3 次才能生成正确的代码，而一个价格偏高的高级前沿模型 1 次就能完美输出，那么选择性能更强、价格较贵的模型反而是时间与金钱的双重最优解。
2. **善用缓存（Prompt Caching）**：如果你的 AI 编程脚本包含很长的系统提示词，或者需要频繁把整个项目的代码骨架传给模型，请务必保证请求前缀一致，触发各大厂商提供的提示缓存折扣，可以省下绝大部分的输入账单费用。
3. **多模型混合编排策略（Multi-Model Strategy）**：在工程实现中，不要把逻辑全部绑定在单一厂商上。可以用旗舰档模型进行顶层架构设计与任务拆解，而把拆解出的具体代码编写、日志解析、单测生成等简单任务交给快速档模型去执行；能挪到低谷时段跑的批处理，就别在高峰时段跑。
4. **非实时任务采用 Batch API**：如果你在写一些代码审查、自动化全库文档生成等不需要秒级返回的工具，可以使用厂商提供的 Batch API，这能大幅降低调用费用。


