# Claude Code and Google Antigravity

> "Be formless, shapeless, like water." — Bruce Lee

In the previous chapter, we conducted a systematic review of the six major archetypes of AI programming tools. If that was a top-down survey of the current software weaponry spectrum, this chapter zeroes in on the two apex predators representing the most extreme, opposing philosophical evolutions within that spectrum. We will subject them to a comprehensive dissection and head-to-head comparison.

They are:

* **Claude Code**: A solitary, surgical blade of an agent. It operates under the belief that "the terminal is everything," pushing the Unix pipeline philosophy to its absolute limit. During the writing of this book, Claude Code was arguably the most potent AI programming tool on the market, bar none, serving as the author's primary daily driver for professional workloads.
* **Google Antigravity**: A sprawling, cross-generational agent mothership. It embraces the philosophy of "multi-agent collaboration with maximal visual affordances." Because the author holds a Google Pro subscription, Antigravity currently serves as the most cost-effective option, making it the author's primary AI driver for personal projects.

These two platforms represent the highest technological crystallization of Anthropic and Google in the domain of software engineering. More importantly, they unveil two radically different evolutionary paradigms for the future of human-machine pair programming. This chapter will plunge you deep into their core architectures. Finally, we will provide a practical, hacker-style guide on how to hijack Claude Code's world-class automated Harness and forcefully power it with the ultra-low-cost DeepSeek model.

## Claude Code

### Product Positioning

Claude Code is a terminal-native AI programming agent (CLI Agent) officially developed by Anthropic. It aggressively rejects any compromise with traditional GUI editors: it isn't a bloated, standalone IDE, nor is it an intrusive sidebar plugin. It is simply a digital hacker avatar lying dormant in your command line, waiting to be invoked.

Its core design philosophy is ruthlessly pure: *"Meet developers where they already live, using the tools they already love."* It plugs directly into the highest execution privileges of your local system environment. Just like a human engineer, it integrates seamlessly with your underlying bash scripts, Git workflows, and CI/CD pipelines.

### Core Engineering Capabilities

| Core Capability | Practical Operational Performance |
| --- | --- |
| **Fully Automated Build Execution** | Throw it a natural language objective; it will autonomously plan the architecture, write the code, troubleshoot local syntax errors, and iterate until the build passes. |
| **Self-Healing Debugging** | Paste a terminal stack trace or assign a specific bug. It will traverse the codebase, locate the root cause, and implement a surgical fix on the spot. |
| **Omniscient Codebase Navigation** | Maintains precise awareness of global project dependencies and AST structures. It easily answers macro questions like, *"Where is this deprecated interface implicitly called across the entire repo?"* |
| **Grunt Work Automation** | Capable of batch-fixing hundreds of Linting errors, autonomously untangling massive Git merge conflicts, and automatically distilling coherent release logs. |
| **MCP Cross-Boundary Integration** | Leveraging the Model Context Protocol (MCP), it can break out of its local sandbox to read Google Drive docs, ingest Figma blueprints, or push task updates directly to Slack and Jira. |

### The Interaction Paradigm

By shedding the constraints of graphical interfaces, Claude Code unlocks highly fluid interaction models natively within the terminal:

#### Interactive Terminal Sandbox

:::tip Prerequisite: Node.js
Claude Code is built on Node.js, meaning a local Node environment is required to execute it. If you aren't familiar with Node.js, please read the [Node.js](nodejs) chapter first before continuing.
:::

```bash
# Official recommended (preferred)
curl -fsSL https://claude.ai/install.sh | bash

# Or via npm (alternative, requires Node.js 18+)
npm install -g @anthropic-ai/claude-code

# Awaken the agent directly inside your project root
cd my-backend-project
claude
```

Executing this drops you into a proprietary, persistent dialogue sandbox where you can issue radical system refactoring commands directly to the agent.

#### Non-Interactive Script Execution

```bash
claude -p "Perform a deep-dive analysis on the project's permission verification architecture and output a comprehensive Markdown security audit."
```

#### Pipe Mode (The Unix Way)

This is the feature that makes veteran UNIX hackers rejoice. Claude Code can be seamlessly chained into standard Linux pipelines to filter, distill, and react to dynamic context in real-time:

```bash
# Analyze recent log snapshot (Note: tail -f never ends and would hang -p mode; use tail -n instead)
tail -n 200 app.log | claude -p "If you detect unknown exceptions, immediately extract the stack trace and provide potential patches."

# Pipe historical crash dumps directly into the agent for fully automated Root Cause Analysis (RCA)
cat crash-error.log | claude -p "Analyze the root cause of these crashes; verify if they correlate with our Redis connection pool overflowing."
```

> **⚠️ Warning:** `claude -p` reads stdin until EOF; `tail -f` never terminates and will cause the command to hang indefinitely. For streaming monitoring, use `tail -n` truncation or sample periodically with a script.

### Under the Hood: Proprietary "Black Tech" Mechanisms

1. **`CLAUDE.md` (The Digital Onboarding Guide)**: This file acts as the absolute anchor for Claude Code's context engineering. By maintaining this markdown file in your project root, you establish your repository's quirky rules, build commands, and strict red lines. It acts as an onboarding document for a newly hired senior engineer; Claude Code ingests and adheres to these rules before taking any action.
2. **Extended Thinking (The Reasoning Chain)**: When confronting bizarre architectural deadlocks, Claude Code engages deep reasoning mode. You can watch its "internal monologue" unfold live in the terminal—dense, high-purity technical self-reflection stripped of conversational fluff.
3. **Auto-Compact (Dynamic Context Pruning)**: During marathon terminal sessions, your context window will eventually hit 95% capacity. When this happens, the tool's underlying harness instantly triggers a lightweight background model. This model compresses and summarizes the core intent of earlier dialogue and expired log data, aggressively pruning the active token footprint back down to a safe operational range.
4. **Sandbox Defense Lines**: Built on platform-native isolation mechanisms (macOS uses Seatbelt / sandbox-exec, Linux uses Namespace / cgroups, Windows uses ACL access control) with permission confirmation and fence isolation for dangerous commands, highly sensitive files, and environment variables, supporting configurable network access policies to strictly prevent the LLM from generating destructive privilege escalation attacks.

### Usage Costs

Claude Code operates on a commercial subscription model with several tiers at different price points (exact prices change often—check the official site). The top tier is generally sufficient for a professional developer's regular-strength daily workloads. However, for extreme edge cases—like forcing the agent into massive, multi-round iterative debugging loops—even this tier can be exhausted. In short: Claude Code is spectacularly capable, but undeniably expensive.

## Google Antigravity

### Product Positioning

If Claude Code is a solitary, elite assassin thriving in hand-to-hand combat, then Google Antigravity is a hovering aircraft carrier, orchestrating legions of specialized foot soldiers in a coordinated war.

Antigravity is Google's flagship IDE for the impending era of fully automated development. While heavily modified from the open-source VS Code foundation, it completely obliterates the traditional IDE philosophy. It heralds the death of the "Human writes code; AI suggests in the sidebar" era, officially ushering in the age where "The Human acts as the Architectural Manager, dispatching Multi-Agents for massive collaborative development."

### The Core Visual Paradigm

Upon launching Antigravity, you are immediately confronted with its defining UI paradigm—a rigid, bilateral division of the engineering workflow:

```text
┌───────────────────────────────────────┬───────────────────────────────────────┐
│                                       │                                       │
│          Agent Manager                │               Editor                  │
│      (The Task Control Center)        │        (The Standard VS Code)         │
│                                       │                                       │
│  [Agent 1: Patching SQL Injection]    │  * 100% Native VS Code Ecosystem      │
│  [Agent 2: Writing User Unit Tests]   │  * Retains all keybindings & plugins  │
│  [Agent 3: Refactoring Frontend UI]   │  * Intuitively review Agent Code Diff │
│                                       │                                       │
└───────────────────────────────────────┴───────────────────────────────────────┘
```

- **Agent Manager (Task Control Center)**: Here, you assume the role of Senior Technical Director. You issue macro-level *Missions*. The system autonomously breaks these down and incubates multiple parallel sub-agents. You can monitor the live lifecycle, logical reasoning, and current bottlenecks of every individual agent in real-time.
- **Editor (Standard Editor)**: The right pane preserves the VS Code environment you already know (your plugins, themes, and muscle memory). Operating from a managerial perspective, you primarily use inline commands (`Cmd+I`) to perform micro-adjustments or meticulously review and approve the massive code diffs submitted by your agents.

### Killer Features of the Agent Mothership

#### Massive Multi-Agent Concurrency

This is the generational leap that destroys traditional chat tools. In standard sidebar AI, you must wait sequentially for the AI to finish typing out an interface before you can issue your next instruction. 
In Antigravity, you simply click "Create New Agent" multiple times. You assign Task A to fix CSS alignment, Task B to update the backend database contracts, and Task C to write the integration tests. These agents execute concurrently in completely isolated virtual context sandboxes, compounding your productivity exponentially.

#### The "Artifacts" System & Proof of Work

Antigravity understands that a human director cannot possibly read tens of thousands of lines of an agent's raw dialogue logs. Therefore, it enforces a strict rule: as agents work, they must compile highly visual "Artifacts" to serve as succinct Proof of Work reports:

| Artifact Type | Engineering Purpose |
| --- | --- |
| **Task Lists** | Structured, checklist-style breakdowns the agent generates before starting work. |
| **Implementation Plans** | Macro architectural blueprints detailing proposed changes before execution. |
| **Walkthroughs** | Post-completion summaries distilling technical changes and test validations. |
| **Screenshots / Video** | The ultimate lifesaver for frontend devs. The agent automatically captures before-and-after UI screenshots and records headless browser sessions interacting with the DOM, empirically proving to the human manager: *"Look, the UI didn't break."* |

Crucially, you can highlight text directly inside these artifacts to leave human feedback, exactly like reviewing a Google Doc. Upon receiving feedback, the agent instantly triggers a new cycle of self-healing iterations.

#### Built-in Chrome Browser Agent

Antigravity is deeply integrated with Google's native Chrome engine. Once an agent finishes writing a frontend component, it can autonomously spin up a headless browser, physically click buttons, fill out forms, and verify logic in a live DOM environment. It isn't just an "Agent that writes code"; it is a "QA Agent that executes comprehensive E2E UI testing."

## Running Claude Code on the DeepSeek Engine

An earlier chapter made a provocative claim: "Models come and go; the harness is the iron camp that endures."

Let's prove it physically. Claude Code is nominally tied to Anthropic models, but it lets you redirect requests to an Anthropic-compatible endpoint via environment variables. And DeepSeek now officially provides both an OpenAI-format endpoint (`https://api.deepseek.com`) and an Anthropic-format endpoint (`https://api.deepseek.com/anthropic`) (verified 2026-12), so this graft no longer needs a third-party proxy — the official endpoint connects directly.

That means we can graft Claude Code's world-class "body" (the harness that knows how to drive terminals and Git) onto DeepSeek's much cheaper "brain"!

The honest caveat first: **this is still an unofficial combination.** Claude Code's harness — tool-calling prompts, context compaction, subagent scheduling — is tuned for Claude models. Swap in another vendor's model and the quality and compatibility are on you, and a version upgrade can break things without notice. If low cost is the actual goal, the more orthodox route is an open-source harness with your own API key (BYOK); the tools chapter covers that. This section's real value is proving that body and brain can be separated — plus giving you a backup when your main tool's quota runs dry.

Here is the full configuration pipeline.

### Prerequisites

1. Claude Code installed locally (official native install recommended; no Node.js required — see earlier in this chapter).
2. An API key from the [DeepSeek Platform](https://platform.deepseek.com/) with some balance in the account.

### Step 1: Plan the Model Mapping

DeepSeek currently has exactly two model IDs (verified 2026-12): `deepseek-flash` (DeepSeek-V4.1-Flash, with vision) and `deepseek-v4-pro` (DeepSeek-V4-Pro, text-only), both with 1M context. **The old `deepseek-chat` / `deepseek-reasoner` IDs were retired on 2026-07-24**; configurations copied from old tutorials will error out.

The mapping is simple: Claude Code's top-tier Opus slot and everyday Sonnet slot point at `deepseek-v4-pro`; the lightweight Haiku slot and subagents point at the cheaper `deepseek-flash`. Running everything on flash also works — lower bill, and you judge the quality trade-off on hard tasks yourself.

### Step 2: Redirect via Environment Variables

> **⚠️ Note:** `ANTHROPIC_BASE_URL` points at DeepSeek's official Anthropic-compatible endpoint, `https://api.deepseek.com/anthropic`. Model names must be real DeepSeek IDs — not Claude model names, and no suffix syntax.

#### 🍏 macOS / Linux (shell profile)

Append the following to your `~/.zshrc` or `~/.bashrc`:

```bash
# =====================================================================
# CLAUDE CODE + DEEPSEEK (official Anthropic-compatible endpoint, verified 2026-12)
# =====================================================================
# 1. Redirect requests to DeepSeek's official Anthropic-compatible endpoint
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic

# 2. Your DeepSeek key
export ANTHROPIC_AUTH_TOKEN="YOUR_DEEPSEEK_API_KEY_XXXXXXXX"

# 3. Model mapping: mainstream slots on v4-pro, lightweight slots on flash
export ANTHROPIC_MODEL="deepseek-v4-pro"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-pro"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-pro"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-flash"
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek-flash"

# 4. Raise the API timeout if needed
export API_TIMEOUT_MS=600000

```

Then run `source ~/.zshrc` to apply.

#### 🪟 Windows (PowerShell, persistent)

```powershell
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://api.deepseek.com/anthropic", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "YOUR_DEEPSEEK_API_KEY_XXXXXX", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_MODEL", "deepseek-v4-pro", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_OPUS_MODEL", "deepseek-v4-pro", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_SONNET_MODEL", "deepseek-v4-pro", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_HAIKU_MODEL", "deepseek-flash", "User")
[System.Environment]::SetEnvironmentVariable("CLAUDE_CODE_SUBAGENT_MODEL", "deepseek-flash", "User")

```

Open a fresh PowerShell window afterwards.

### Step 3: Cold-Start Verification

In any project root, simply run:

```bash
claude

```

Claude Code starts as usual, but from this second on, the compute behind your complex multi-step refactoring tasks is DeepSeek's model. Test with a small task first — confirm tool calls, file edits, and command execution all behave — before handing it anything big. Unofficial combinations don't get to skip verification.


## Red Lines, Pain Points, and Costs of Core Swapping

This "core swap" can cut your token bill substantially, but cross-vendor compatibility has physical limits. Watch for these landmines:

1. The harness is tuned for Claude. Tool-call formats, thinking-field parsing, and context-compaction strategy all assume Claude is on the other end. DeepSeek's thinking mode and tool-calling habits differ in details, so long complex tasks may occasionally lose the thread. That's not anyone's bug; it's the price of the combination.
2. Prompt-caching economics change. Claude Code leans heavily on prompt caching to control long-session cost and time-to-first-token. On DeepSeek's endpoint, cache rules and pricing are DeepSeek's (cache hits are genuinely cheap, but peak hours double the price — see the pricing table in the API chapter), so latency and bills in long conversations may not match the native experience.
3. The escape hatch back to native. If DeepSeek's model loops endlessly on a large refactor, don't panic:
   * macOS/Linux (temporary): `unset ANTHROPIC_BASE_URL` (current shell only; also remove the persisted lines from `~/.zshrc`).
   * macOS/Linux (permanent): delete the `export` lines above from `~/.zshrc` / `~/.bashrc` and run `source ~/.zshrc`.
   * Windows: run `[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", $null, "User")`, remove the remaining variables from the system environment settings, and restart the terminal. Claude Code falls back to the official servers immediately.

DeepSeek can't match native Claude on the hardest tasks, but its price advantage makes it the author's backup AI coding tool at home. When the main tool hits its plan limits, Claude Code + DeepSeek steps in.
