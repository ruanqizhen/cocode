# AI Programming Tools

> "A workman is only as good as his tools." — English Proverb

Foundation models are powerful, but if every small piece of code requires a trip to a web page to ask a question, that is still not convenient.

Fortunately, there are now plenty of programming tools that call the model for you and make programming simpler. In human–AI collaboration, the model plays the "brain" and the tool is the "body."

One warning first: this is the fastest-expiring chapter in the book. In the second half of 2026, several leading tools were acquired, renamed, or shut down in quick succession — Cursor became Grok Build, Windsurf became Devin Desktop, and Google folded Gemini CLI and Jules into Antigravity. Product names and prices change every few months; the names and billing models in this chapter were verified in 2026-12, and after that you should check the official sites. But the division of labor between tool and model, and the selection framework at the end, do not expire when a product is renamed. Read the names as examples and the framework as the actual text.

---

## Cognitive Evolution: The Brain vs. The Body

### What is a Foundation Model?

AI models (e.g. Claude, GPT, Gemini, DeepSeek) are large language models trained by AI vendors. They are pure "intelligence engines": you give text in, they return text out. A model by itself cannot read your local files, run build commands, or modify your project code. It is just a highly intelligent "thinker."

### What is an AI Programming Tool?

AI programming tools (e.g. Claude Code, Codex, GitHub Copilot, Grok Build, Antigravity) are applications built around a model. They are the "executive body" that lets the brain interact with the outside world. The tool layer handles these high-frequency engineering tasks:

* **Context collection:** automatically reading files in your codebase, indexing dependencies, parsing abstract syntax trees (ASTs).
* **Prompt construction:** packaging your request, the relevant code, local error output, and project rule files into a structured prompt for the model.
* **Action execution:** taking the model's instructions and turning them into real local operations, such as editing files precisely or running tests in the terminal.
* **Interface:** diff previews in the editor, sidebar chat, and permission approvals.

### The Trinity Analogy

We can map this collaboration onto the human body:

| Role | Analogy | Responsibility |
| --- | --- | --- |
| **AI model** | Brain | Hard logical reasoning, semantic inference, code generation |
| **AI programming tool** | Body + senses | Seeing (reading code, catching errors), hearing (receiving instructions), doing (reading/writing files, running tests) |
| **Harness (underlying framework)** | Nervous system | Decides how information is processed and passed along; the key engineering design that separates one tool from another |

Without a tool, a model is a "brain in a jar" — full of skill, unable to change the physical world. Without a model, a tool is a soulless shell — hands and feet, but blind.

---

## From General Agent to Programming Agent

In the previous chapter we took apart the general-purpose AI Agent and its "perceive–reason–act–evaluate" loop. The Agent's core appeal is that it breaks out of passive question-and-answer: it has hands (tool use) and a capacity for self-correction (reflection).

So when that general Agent philosophy lands in software engineering, what shape does it take?

**In one sentence: today's mainstream AI programming tools are, in essence, vertical AI Agents specialized for software development.** Just as a self-driving car is an Agent specialized for physical roads, Claude Code and Codex are Agents that move through the world of code.

### The Evolution: How Programming Tools Became Agents

AI programming tools did not enter the Agent era overnight. They went through three distinct generations as model capability grew:

#### Generation 1: Code Completion (2021–2023)

* **Representatives:** early GitHub Copilot, Tabnine
* **Workflow:** `developer types ➔ AI predicts the next line ➔ developer presses Tab to accept`
* **Agent level:** zero. No tool calling, no autonomy. Not an Agent — a statistically advanced "smart input method."

#### Generation 2: Conversational Assistant (2023–2024)

* **Representatives:** ChatGPT on the web writing code, Copilot Chat sidebar
* **Workflow:** `developer asks ➔ AI generates a code snippet ➔ developer copy-pastes it into the IDE`
* **Agent level:** very low. It understands complex requirements and writes good code, but with no tools — it cannot read your files or run a build — it is still not an Agent, just a Q&A system that knows programming.

#### Generation 3: Autonomous Programming Agent (2024–present)

* **Representatives:** Claude Code, Codex, Aider, OpenCode, and the Agent modes inside the various editors
* **Workflow:** `developer describes the goal ➔ AI searches the codebase on its own ➔ makes a plan ➔ rewrites files ➔ runs tests in the terminal ➔ tests fail ➔ analyzes the logs ➔ edits again ➔ retests until green ➔ reports back`
* **Agent level:** complete. **Hands and feet (tool calling), opinions (autonomous decisions), a closed loop (retry and correct). This is the standard Agent form.**

Generation 3 is still splitting internally: first the local Agent that sits on your machine while you watch it work, then the background Agent you dispatch to the cloud or a background session and review when it is done. That split is the first question in the selection framework below.

### Architectural Mapping: Agent Components in Programming Tools

The standard Agent components from the previous chapter map precisely onto the tools you use every day:

| Generic Agent component | Implementation in AI coding tools |
| --- | --- |
| **LLM (brain)** | The underlying model, in four tiers — flagship, workhorse, fast, and open-weight. See "Model Tiers" later in this chapter for 2026-12 examples |
| **Tools / Tool Use (hands and feet)** | File read/write APIs, terminal command runners, codebase semantic search, built-in browser, linter static checks |
| **Short-term memory** | Live chat history, the currently trimmed and stitched context window |
| **Long-term memory (Knowledge)** | Project rule files. The cross-tool entry point is `AGENTS.md`; tools also have their own files (e.g. `CLAUDE.md`). The old `.cursorrules` is legacy — do not write new rules there |
| **Planning** | Built-in "Plan Mode" (produce a multi-step plan before touching code), plus spec files (see the planning chapter) |
| **Perception** | Whole-repo indexing, dependency-tree parsing, AST analysis, code search |
| **Evaluation** | Automated test frameworks (e.g. Jest, Pytest), compiler error interception |
| **Feedback loop** | Self-correction on execution errors: `test fails ➔ collect logs ➔ reflect ➔ regenerate code ➔ recompile` |

### The Automation Spectrum

The current ecosystem is not a binary choice between "Agent" and "Non-Agent"; it is a continuous spectrum:

```mermaid
flowchart TD
    %% Layer 1: tool categories (horizontal spectrum)
    A1["**Code Completion**<br>(real-time Tab prediction)"]
    B1["**Conversational Assistant**<br>(chat sidebar)"]
    C1["**Semi-Autonomous Agent**<br>(local Agent mode)"]
    D1["**Fully Autonomous Cloud/Background Agent**<br>(end-to-end hosted environment)"]

    A1 --> B1 --> C1 --> D1

    %% Layer 2: Agent or not
    A2["❌ Not an Agent"]
    B2["❌ Not an Agent"]
    C2["✅ Agent"]
    D2["✅ Agent"]

    %% Layer 3: representatives
    A3["**Representatives:**<br>Tabnine"]
    B3["**Representatives:**<br>ChatGPT on the web"]
    C3["**Representatives:**<br>Claude Code / Codex running locally"]
    D3["**Representatives:**<br>Devin / Codex cloud / Claude Code Web"]

    A1 --- A2 --- A3
    B1 --- B2 --- B3
    C1 --- C2 --- C3
    D1 --- D2 --- D3

    style A2 fill:#ffebee,stroke:#c62828,stroke-width:1px
    style B2 fill:#ffebee,stroke:#c62828,stroke-width:1px
    style C2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px
    style D2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px

    style A1 fill:#f5f5f5,stroke:#616161
    style B1 fill:#f5f5f5,stroke:#616161
    style C1 fill:#f5f5f5,stroke:#616161
    style D1 fill:#f5f5f5,stroke:#616161
```

**The gold standard for whether a tool has crossed the Agent threshold: does it combine autonomous tool calling with a multi-round self-correction loop that needs no human intervention?**

### Concept Sandbox: Dissecting a Small Automation Script

To see the underlying logic clearly, take the Agent theory from the previous chapter and apply it to a tiny experiment: a Python script that calls a model API to control a Windows desktop.

* **Brain (LLM):** the model API you call over the network.
* **Hands and feet (Tools):** local functions you write with PyAutoGUI — simulated mouse clicks, keystrokes, screenshots.
* **Decision mechanism (Function Calling):** the model looks at the current screenshot, reasons about the state, and decides which function to call (it sees the file needs saving, so it calls "click the save button").
* **Feedback loop (Agent Loop):** the new state of Windows after the click — success, or an error dialog — goes back to the model as fresh input, and it decides whether to proceed or retry.

The project is tiny, but its working philosophy is identical to Claude Code or Codex. The only difference: a commercial programming Agent's toolbox holds "AST parsing, Git commits, lint checks, and test runners," while your homemade Agent's toolbox holds "low-level Windows APIs."

---

## Architecture

For any AI programming tool, the harness — the underlying framework — decides the final experience. The same model can perform very differently in different tools, because prompt construction and context management differ enormously. A well-built tool, with good context retrieval and instructions tuned for a specific model, can let a mid-tier model outfight a top-tier model running "bare" in a crude tool.

Here is the standard closed loop between a programming Agent and a model API:

```mermaid
flowchart TD
    A[User states a request] --> B[Tool layer: collect context in depth]
    B --> C[Tool layer: construct the prompt]
    C --> D[API routing: send to the model]
    D --> E[Model: reasons and returns a structured response]
    E --> F[Tool layer: parse the response instructions]
    F --> G[Tool layer: execute local actions and apply edits]
    G --> H[User: preview and review the changes]
```

### How Tools Bind to Models: Four Camps

Tools take four broad stances toward models. Note that this landscape flipped once in the second half of 2026:

* **Model vendors, every surface:** Claude Code (Anthropic), Codex (OpenAI), Antigravity (Google). Model and tool come from the same company, and the tool is tuned deeply to that model's reasoning style, tool-call format, and context behavior. These tools no longer come in one shape, either — terminal, IDE, desktop app, web, and cloud are all covered, so you can dispatch work from whichever surface you are on. The cost: you are basically limited to that vendor's models.
* **Platform, many models:** GitHub Copilot is the representative. It does not make models; it wires many vendors' models into one tool, and its Fusion mode goes further — within a single task it routes turn by turn among models, sending easy turns to cheap ones and hard turns to strong ones. Its edge is distribution and scheduling, not the model itself.
* **Open-source harness:** OpenCode, Pi, Aider, Cline. The tool itself is open source; you bring your own key (BYOK) and run whichever model you like, including local models. The edge is transparency and control: how the prompt is assembled and how context is trimmed are things you can see and change.
* **Editor vendors:** Grok Build (formerly Cursor), Devin Desktop (formerly Windsurf), Zed, Kiro. Editor first, Agent embedded in it. This camp changed its stance the most: Cursor used to be the flagship of the "model-agnostic free camp," but after SpaceX acquired Anysphere it was renamed Grok Build on 2026-11-30, the old $20 Pro plan closed to new users, and third-party models (Claude, GPT, etc.) are now billed separately at API prices — it went from the most open tool to one tightly bound to its own model. **Do not choose a tool based on last year's impression; this year's stance may have reversed.**

---

## The New Map: Ask Three Questions First

The previous edition of this chapter classified tools by "IDE vs. plugin vs. CLI." That no longer works: Claude Code is simultaneously a terminal tool, an IDE integration, a desktop app, and a web service, and so is Codex. Forcing either into one box is wrong.

What actually distinguishes tools now is three questions:

1. **Where does the Agent run?** Locally (your machine, you watching), in the background (your machine, you not watching), or in the cloud (the vendor's machine, you only review the result). This decides whether code has to leave your machine, whether tasks can run in parallel, and whether you can step in mid-task.
2. **Whose identity and permissions does it use?** A local Agent uses your account, your credentials, your file permissions — it can do everything you can do, and its mistakes are on your record. A cloud Agent needs you to grant it repository access; it submits PRs under its own identity, with permissions that can be narrowed and audited, but you must decide the scope of that grant up front.
3. **How is it billed?** Four models: subscription with included allowance (flat monthly fee, rate-limited or cut off when exhausted), credits converted from tokens (prepaid points, deducted by use), API pay-as-you-go (billed directly per token), and BYOK (the tool is free or open source; you settle model costs with the model vendor yourself). This decides whether your bill is predictable and whether heavy use gets you throttled without warning.

With those three questions in hand, here is the main field as of 2026-12. Each tool is tagged with where it runs, whose identity it uses, and how it bills.

### 1. Model Vendors' Every-Surface Agents

**Claude Code (Anthropic).** It started as a terminal tool and now spans terminal, IDE integration, desktop app, and web. Its ecosystem pieces are complete: hooks (deterministic checks inserted at key moments), plugins (skills, subagents, commands, hooks, and MCP configuration bundled for installation), skills, subagents, and MCP are all first-class — later chapters cover each in turn. Runs: mostly local, with web/background forms. Identity: your permissions locally. Billing: subscription with included allowance, or API pay-as-you-go.

**Codex (OpenAI).** The previous edition of this chapter never mentioned Codex at all; that was its biggest gap, so here is the full picture. Codex is OpenAI's programming Agent, spread across the same surfaces: CLI, desktop app, IDE integration, and cloud. Two things deserve emphasis. First, its CLI is open source — the tool layer is transparent, so you can see how it assembles prompts and manages context, which is rare among vendor tools. Second, it is included in the ChatGPT subscription, so if you already pay for ChatGPT you do not need to buy a separate programming tool; and its cloud form lets you dispatch tasks to a remote environment to run in parallel, then review the resulting PRs. Runs: local + cloud. Identity: your permissions locally; granted repository access in the cloud. Billing: subscription with included allowance, or API pay-as-you-go.

**Google Antigravity.** Google consolidated three product lines into one platform: Antigravity 2.0 includes a desktop app, a CLI, an IDE extension, and an SDK; the consumer Gemini CLI shut down on 2026-06-18 and moved into the Antigravity CLI; and Jules, the early cloud Agent, went read-only and shuts down on 2026-12-31, with Antigravity as its successor. In other words, there is now exactly one door into Google's programming Agent. Runs: mostly local, with multi-agent orchestration inside the platform. Identity: your permissions locally. Billing: under Google's subscription and allowance system — check the official site.

The shared strength of this camp: model and tool from the same source, tuned to each other. The shared cost: changing models means changing tools. Before choosing this camp, make sure you are willing to live with that vendor's models long-term.

### 2. Platform, Many Models: GitHub Copilot

Copilot occupies a unique position: it does not live in one editor but spreads across many editors, a CLI, and the cloud, and it is not bound to one vendor's models. In 2026-06 its billing moved from premium requests (charged per request) to AI Credits (points converted from tokens) — a change that says a lot: when one Agent task can burn hundreds of thousands of tokens, per-request billing collapses, and the whole industry is converging on token-converted billing. Its Fusion mode goes a step further, routing turn by turn among several vendors' models within one task; you do not pick the model, it picks for you, and the bill reflects actual consumption. Runs: local editors + CLI + cloud. Identity: tied to your GitHub account and organization policies; enterprise audit and permission management are its strengths. Billing: subscription + AI Credits.

### 3. AI-Native Editors

Editors designed around the AI experience from the ground up, where AI is not an accessory in a menu but the organizer of the editing flow. The advantage is continuity — inline chat, whole-repo indexing, and diff review in one motion. The disadvantages are editor migration cost, and that a vendor's stance can change overnight (see Grok Build).

* **Grok Build (formerly Cursor):** renamed on 2026-11-30. The editor is still the editor, but billing and model stance have reversed: the old $20 Pro is closed to new users, its own models come with the subscription, and third-party models are billed separately at API prices. Existing users should do the math before migrating.
* **Devin Desktop (formerly Windsurf):** renamed on 2026-06-02 after Cognition acquired Windsurf; the desktop editor and cloud Devin now connect and share one allowance, and the once-headline Cascade has been demoted to legacy. Its pitch is now the pair: local editor plus cloud autonomous Agent.
* **Zed:** the editor-first camp — the Agent is a first-class feature inside the editor, rather than the editor revolving around the Agent. For people who care about the editor's own feel first.
* **Kiro:** the representative of spec-driven development; its workflow makes you write requirements, design, and task spec files before the Agent touches code. For teams whose requirements need a paper trail and whose acceptance criteria must be written down (see the planning chapter on spec-driven development).

Runs: local. Identity: your permissions. Billing: mostly subscription with included allowance; third-party models may cost extra — check the official site.

### 4. Open-Source Harnesses and BYOK

**OpenCode, Pi, Aider, and Cline** form this camp: the tool is open source (MIT and similar licenses), you bring your own API keys, and you run any model you like, including local ones. Aider is the veteran terminal tool with mature auto-Git-commit support; Cline is an editor plugin; OpenCode and Pi are the newer harnesses built around model independence and hackability.

Do the math honestly with this camp: the tool is free, but models are billed per token, so the bill tracks usage exactly, and heavy use is not necessarily cheaper than a subscription. Its real value is three things: no vendor can hold you hostage with a rename, a price change, or a shutdown; you can use low-cost and local models, so code never has to leave your machine; and the harness is transparent, so when something goes wrong you can inspect and fix it yourself. It suits people willing to manage their own keys and bills.

**Amp** is this camp's cloud variant: the Agent runs in an isolated cloud environment (an "orb") and bills by usage. You maintain no local environment; in exchange, your code goes into its cloud and the bill follows usage.

Runs: local (Amp: cloud). Identity: your permissions and your keys (Amp: granted access). Billing: BYOK per token (Amp: by usage).

### 5. Cloud Autonomous Agents and Review Agents

**Cloud autonomous agents:** you hand over a task description ("fix GitHub issue #102 and make the tests pass"), it works independently in a remote isolated environment, and it comes back with a PR. Representatives include Devin, Codex cloud, and Claude Code Web. Good for well-defined, long-running, parallelizable tasks; the downside is the weakest real-time control — when a task goes off the rails you find out late, and under usage billing an agent spinning in circles still burns money. So the precondition for dispatching cloud work is clear acceptance criteria and runnable tests. Without those, a cloud Agent is just manufacturing PRs for you to review, from a distance.

**PR / code review agents:** they do not interrupt your coding; they review PRs asynchronously — CodeRabbit and Copilot Code Review, for example. They are good at catching local defects: null dereferences, boundary conditions, security holes, style inconsistencies. They cannot judge whether the business logic is right. Their role is inspector, not architect.

Runs: cloud. Identity: granted repository access, which should be narrowed to the minimum. Billing: subscription allowance or usage-based — check the official site.

### 6. Web App Generators

Built for fast prototype validation: one sentence generates a full-stack web app with a database, deployed in one click. Representatives include Bolt, Lovable, v0, and Replit Agent. Zero coding barrier and extremely fast from idea to running artifact — excellent for MVPs and internal tools. The downside is equally clear: the generated code is often a black box, hard to maintain in detail or refactor at scale, and not a foundation for production systems. What happens after generation — where the data lives, how to export the code, keeping keys out of the front end — matters more than generating one more app; the introductory part of this book covers that.

Runs: cloud. Identity: platform account. Billing: mostly subscription allowance.

---

## Model Tiers (2026-12)

The tool is the body and the model is the brain, so choosing a tool means choosing a model. But model names expire even faster than tool names, so this section talks about tiers; the specific models are dated examples:

| Tier | Role | Examples as of 2026-12 |
| --- | --- | --- |
| Flagship | The hardest reasoning and refactoring; highest price | Claude Fable 5.2 / Opus 5.5, GPT-6.2 Astra, Gemini 4 Carbon |
| Workhorse | The daily driver for programming; balance of capability and price | Claude Sonnet 5.5, GPT-6.2 Sol, Gemini 4 Neon |
| Fast / low-cost | Completion, small edits, high-frequency minor tasks | Gemini 4 Hydrogen, DeepSeek V4.1 Flash |
| Value API | Near-workhorse coding ability at low prices | DeepSeek V4 Pro / V4.1 Flash |
| Open-weight | Self-hostable; can run locally or in private environments | Kimi, Qwen, GLM series |

Two structural changes matter more than any specific model name:

1. **A 1M-token context window is now standard across vendors**, no longer one company's exclusive selling point. Context management therefore shifts from "the window is too small" to "the window is big, so why manage it at all" — context rot, cache hits, what to feed and what to leave out. See the context chapter.
2. **The billing model matters more than the unit price.** The same tier of model, placed under subscription allowance, credit conversion, API pay-as-you-go, or BYOK, produces completely different actual spending and throttling experiences. Do not memorize price tables; choose the billing model first, then compare prices within it, and check official sites for the numbers. The cost-control chapter goes into detail.

---

## Tool Selection Framework

Faced with this map, choose in the following order. Do not start by comparing feature tables.

**Step 1: decide where it runs.** Can the code leave your machine? Company and client code often comes with explicit rules, and that alone can rule out the cloud category. Do tasks need to run in parallel, or while you sleep? If so, you need a background or cloud form; if not, a local Agent is the easiest to control.

**Step 2: decide identity and permissions.** A local Agent inherits all of your permissions — convenient, but you must accept that it edits files, runs commands, and commits code as you, which makes permission approvals and sandbox settings non-optional. A cloud Agent uses a granted identity whose permissions can be narrowed and audited, but you must decide the repository scope up front. For team use, also weigh organization policies, audit logs, and cost attribution, where platform tools like Copilot are typically strong.

**Step 3: decide the billing model.** Steady usage and a predictable bill: subscription with included allowance. Spiky usage and pay-for-what-you-use: credit conversion or API pay-as-you-go. Low-cost models, local models, or mixing several vendors: open-source harness + BYOK. Remember that a subscription "allowance" is not unlimited — heavy use hits rate limits first, and the experience of hitting that wall is part of the cost.

**Step 4: only now compare workflow feel.** Editor flow (AI-native editors), terminal flow (Claude Code / Codex CLI / Aider), spec-first (Kiro), one-sentence generation (web app generators). Feel has no better or worse, only fit. The first three steps are constraints; the fourth is preference.

### Layered Combination Strategy

Professional developers rarely bet on one tool for everything; they combine in layers:

* **Light cavalry (real-time Tab completion):** the editor's built-in fast small model, millisecond follow-along.
* **Main force (daily features, small edits):** a workhorse-tier model in whichever editor or terminal Agent feels natural to you.
* **Special forces (complex refactoring, global bug hunts):** switch to a flagship model with full reasoning effort for long tasks; well-defined parallel tasks can be dispatched to cloud/background Agents.
* **Rear inspector (asynchronous review):** a review agent on your PRs catches local defects first; humans then review the business logic.

The precondition for combining tools is writing your rules once: project rules go in `AGENTS.md` as the cross-tool entry point, and tool-specific config holds only the differences. That way, switching or adding tools does not lose what you have accumulated.

---

## Future Trends

1. **The harness often matters more than the model itself.**
Do not worship a model's raw intelligence scores. A finely polished tool layer — excellent context retrieval, elegant trimming of code fragments, prevention of context rot — can let a mid-tier model outperform a top-tier model running "bare" in a crude tool.
2. **Models rotate, tools rotate too; the rules you accumulate are the permanent camp.**
The previous edition of this chapter said "models get reshuffled, the tool is the camp." The facts of 2026 say tools also get acquired, renamed, and shut down — the camp can collapse too. What you can actually take with you is what you have deposited in your repository: project rules in `AGENTS.md`, spec files, tests, skills, and workflow habits. They live in your repo and depend on no vendor. Choose tools for the present; write rules for the long term.
3. **Multi-model routing is becoming a product.**
Copilot Fusion routing turn by turn among several vendors' models is this trend made tangible: easy work goes to cheap small models, hard work to flagship reasoning models, and the harness does the scheduling. The competitive frontier is shifting from "whose model is stronger" to "whose harness schedules more cleverly and keeps the bill clearer."
