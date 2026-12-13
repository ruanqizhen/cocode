# Claude Code, Codex, and Google Antigravity

> "Be formless, shapeless, like water." — Bruce Lee

In the previous chapter, we surveyed the major forms AI programming tools take. If that was a top-down map of the arsenal, this chapter picks three of its most representative tools and looks at how each one thinks and fights. Tool shapes and pricing change fast; this chapter was verified in 2026-12, and current features and plans are whatever the vendors' official sites say.

They are:

* **Claude Code**: Anthropic's coding agent. It started in the terminal and now spans terminal, IDE, desktop app, and web, all sharing one engine. It is the author's primary tool at work.
* **Codex**: OpenAI's coding agent, likewise spanning CLI, desktop, IDE, and cloud, and included in ChatGPT subscriptions.
* **Google Antigravity**: Google's multi-agent development platform, iterated to its 2.0 form in 2026 (desktop app + CLI + IDE extension + SDK). Since the author already pays for a Google subscription, it is one of his main tools at home.

What the three share: each comes from a model vendor, with model and harness tuned together. Where they differ is which surface human–machine collaboration lives on, and how the agent goes about its work. At the end of the chapter there's also a practical guide to running Claude Code on DeepSeek models — proof that body and brain can be separated.


## Claude Code

### Product Positioning

Claude Code is Anthropic's official AI programming agent. It started life as a terminal-native tool — lying dormant in your shell, waiting to be invoked — but by late 2026 it is no longer terminal-only: terminal, VS Code / JetBrains and other IDEs, desktop app, and web are multiple surfaces over the same engine and configuration. Work on whichever surface suits you; project rules, skills, and subagents don't need maintaining twice.

Its core philosophy hasn't changed: *"Meet developers where they already live, using the tools they already love."* It works directly inside your local project, integrating with your scripts, Git workflows, and CI/CD pipelines like a human engineer would.

### Core Engineering Capabilities

| Core Capability | What It Looks Like in Practice |
| --- | --- |
| Fully automated builds | Give it a natural-language goal; it plans, writes code, hunts local syntax errors, and iterates until things run. |
| Self-healing debugging | Paste a stack trace or assign a bug; it traverses the codebase, finds the root cause, and fixes it in place. |
| Codebase navigation | Maintains a sense of global project structure; answers macro questions like "where is this deprecated interface implicitly called?" |
| Grunt-work automation | Batch-fixing lint errors, resolving Git merge conflicts, distilling release notes. |
| MCP integration | Via the Model Context Protocol, it can connect to external tools and data sources, bringing document reading and ticket wrangling into the workflow. |
| Subagents and multi-agent orchestration | Spawn subagents to split work, or use agent teams and dynamic workflows to orchestrate dozens of agents in parallel; background sessions can be parked, resumed, and inspected. |
| Extensibility | Hooks (deterministic checks at key points), skills (reusable workflow packages), plugins (skills, subagents, commands, hooks, and MCP config bundled for install). |
| Safety and rollback | Sandbox and permission modes (including auto mode) control what it may touch; checkpoint / rewind rolls changes back to an earlier state. |

### Installation and Interaction

The official recommendation is the native install — no Node.js prerequisite, and it auto-updates (verified 2026-12):

```bash
# macOS / Linux / WSL
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Package managers such as Homebrew / WinGet also work. The npm global install (`npm install -g @anthropic-ai/claude-code`) is still available but is the fallback route, and it does require Node.js first (version requirements per official docs). If Node.js and npm are unfamiliar, the appendix chapter [Node.js and npm](nodejs) explains the ecosystem — but note that it's background reading, not a prerequisite for using Claude Code.

Once installed, wake it up in your project root:

```bash
cd my-backend-project
claude
```

#### Interactive Mode

The terminal drops you into a dialogue interface where you can issue refactoring commands directly. The IDE, desktop, and web surfaces are different shells over the same engine: handy when you want to watch edits land in your editor, or park a long task in a background session and come back to check, resume, or stop it later, instead of babysitting one terminal window.

#### Non-Interactive Script Execution

```bash
claude -p "Perform a deep-dive analysis on the project's permission verification architecture and output a comprehensive Markdown security audit."
```

#### Pipe Mode (The Unix Way)

This is the feature that makes veteran UNIX hackers rejoice. Claude Code can be chained into standard Linux pipelines to filter, distill, and react to dynamic context in real time:

```bash
# Analyze recent log snapshot (Note: tail -f never ends and would hang -p mode; use tail -n instead)
tail -n 200 app.log | claude -p "If you detect unknown exceptions, immediately extract the stack trace and provide potential patches."

# Pipe historical crash dumps directly into the agent for fully automated Root Cause Analysis (RCA)
cat crash-error.log | claude -p "Analyze the root cause of these crashes; verify if they correlate with our Redis connection pool overflowing."
```

> **⚠️ Warning:** `claude -p` reads stdin until EOF; `tail -f` never terminates and will cause the command to hang indefinitely. For streaming monitoring, use `tail -n` truncation or sample periodically with a script.

### Key Mechanisms

1. **`CLAUDE.md` and `AGENTS.md` (the digital onboarding guide)**: Keep a rules file in your project root — the project's quirky conventions, build commands, hard red lines — and Claude Code reads it before acting. The cross-tool standard file is `AGENTS.md`: if a project has no `CLAUDE.md`, Claude Code reads `AGENTS.md` directly; if both exist, it reads only `CLAUDE.md` by default, and you can pull the shared rules in with `@AGENTS.md` inside `CLAUDE.md` instead of maintaining two copies.
2. **Thinking and reasoning effort**: On hard problems the model reasons internally before acting, and the depth is adjustable. Low effort for simple tasks saves money and time; save high effort for hard ones. This matters far more than temperature (see the API chapter).
3. **Auto-compact (context compression)**: As a session grows toward the context limit, the harness compresses earlier conversation into a summary to control active token usage. Compression inevitably loses detail, so important conclusions belong in files, not in the hope that it remembers everything.
4. **Hooks, skills, and plugins**: Rules written in a prompt are merely advice the model may ignore; hooks insert deterministic checks around tool calls and actually block what must be blocked. Skills package reusable workflows; plugins bundle skills, subagents, commands, hooks, and MCP configuration into one installable unit.
5. **Subagents, teams, and background sessions**: Subagents split off subtasks, agent teams and dynamic workflows orchestrate larger parallel efforts, and background sessions let long tasks run detached from your terminal. More parallelism means a bigger bill and a bigger review burden — decide your budget and acceptance criteria first.
6. **Sandbox, permission modes, and rollback**: The sandbox and permission modes (including auto mode) decide which commands it may run, which files it may touch, and whether it may reach the network; checkpoint / rewind rolls changes back. The wider you open permissions, the more carefully sandbox and rollback need configuring.

### Usage Costs

Claude Code operates on a commercial subscription model with several tiers at different price points (exact prices change often—check the official site). The top tier is generally sufficient for a professional developer's regular-strength daily workloads. However, for extreme edge cases—like forcing the agent into massive, multi-round iterative debugging loops—even this tier can be exhausted. In short: Claude Code is spectacularly capable, but undeniably expensive.

## Codex

Codex is OpenAI's coding agent, in the same class as Claude Code: a model vendor building its own agent, model and harness tuned together. It spans CLI, desktop app, IDE, and cloud surfaces, and is included in ChatGPT subscriptions (verified 2026-12).

Side by side, the meaningful differences are not "who is smarter" — model tiers reshuffle every quarter — but these three things:

| | Claude Code | Codex | Google Antigravity |
| --- | --- | --- | --- |
| Vendor | Anthropic | OpenAI | Google |
| Main surfaces | Terminal-born, extended to IDE / desktop / web | CLI / desktop / IDE / cloud | Platform form: desktop app + CLI + IDE extension + SDK |
| Billing | Its own subscription tiers | Included in ChatGPT subscriptions | Inside Google's subscription system |
| Style | Works inside your existing environment | Same, with cloud tasks as one wing | Emphasizes multi-agent scheduling and task management |

Features, quotas, and prices change quickly, so no itemized list here — official sites are authoritative. A plain selection rule: whichever subscription you already pay for, learn that vendor's agent properly first. If you truly want a head-to-head, run a few real tasks from your own project through each and compare quality, time, and bill — not keynote slides.

## Google Antigravity

### Product Positioning

If Claude Code is a duelist, Google Antigravity aspires to be the aircraft carrier commanding many agents at once.

It began in IDE form and by 2026 had iterated into a 2.0 platform: desktop app, CLI, IDE extension, and SDK side by side (verified 2026-12). Google's other agent lines have been folding into it: the consumer Gemini CLI shut down on 2026-06-18 and moved to the Antigravity CLI; Jules, the earlier cloud coding agent, went read-only and shuts down on 2026-12-31, with Antigravity as its successor. On Google's side, there is now one front door.

Its core proposition: humans graduate from "writing code line by line while AI suggests from a sidebar" to "acting as architect, scheduling multiple agents in parallel." Several agents can advance different tasks at once — one fixing frontend styling, one changing a backend contract, one writing unit tests — while the human sets goals, reviews output, and approves merges.

### Which Surface for Which Layer of Work

* **Desktop app**: The task-management home base; watch several agents' progress and review the plans, diffs, and verification results they hand back.
* **CLI**: One-off terminal tasks and scripted calls; it inherits the old consumer Gemini CLI's role.
* **IDE extension**: Back in the editor for fine-grained local adjustments.
* **SDK**: Embed its agent capabilities into your own programs.

Interface details iterate quickly, and this book deliberately doesn't catalog buttons and shortcuts — that is exactly what expired fastest in the previous edition. Use the official docs and in-app guidance. What doesn't change is the working pattern: goals go to the agents, output comes back as reviewable artifacts (plans, diffs, test results), and the human decides.

### Choosing Between It and Claude Code

Neither replaces the other. Claude Code's strength is working flush against your existing terminal, scripts, and Git pipeline — deep single-agent work. Antigravity's strength is platform-style multi-agent scheduling, plus a cost structure tied to Google subscriptions. The author uses Claude Code at work and Antigravity at home purely out of subscription and habit; that is not a selection verdict.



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
