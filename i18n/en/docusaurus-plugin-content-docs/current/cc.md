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



## Hijacking Claude Code: Running on the DeepSeek Engine

In our previous chapter covering future trends, we posited a highly disruptive thesis: *"The Models are the disposable foot soldiers; the Tooling Harness is the iron-clad fortress."*

To practically demonstrate this thesis, we are going to get our hands dirty. While Claude Code officially locks its ecosystem to Anthropic's proprietary models, the community has verified that requests can be routed to a compatible proxy layer via environment variables. DeepSeek officially promotes its OpenAI-compatible interface (`https://api.deepseek.com`), while Anthropic compatibility requires a third-party proxy (such as LiteLLM Proxy or a community Claude-to-OpenAI forwarding layer) or a proxy endpoint that supports Anthropic format passthrough.

This means we can use environment variable spoofing to surgically graft Claude Code—the world-class, terminal-controlling "Harness"—directly onto the immensely cost-effective DeepSeek "Brain," effectively slashing our API costs to a mere fraction of standard Western vendors. Note: this is an unofficial usage and compatibility may change with versions.

Here is the complete, production-grade configuration pipeline required to pull off this heist.

### Prerequisites

1. Ensure a local Node.js environment (v18+) is installed.
2. Log into the [DeepSeek Developer Platform](https://platform.deepseek.com/), generate a fresh `sk-` format API Key, and ensure the account is funded.

### Step 1: Global Installation of Claude Code

Execute the official installation command in your host terminal (official native script is preferred, npm is alternative):

```bash
# Official recommended (preferred)
curl -fsSL https://claude.ai/install.sh | bash

# Or via npm (alternative, requires Node.js 18+)
npm install -g @anthropic-ai/claude-code
```

### Step 2: Environment Variable Hijacking

We must leverage OS environment variables to route Claude Code's network traffic to a compatible proxy layer, specifying the model identifier at request time.

> **⚠️ Important:** `https://api.deepseek.com/anthropic` is NOT an official stable Anthropic-compatible endpoint provided by DeepSeek. You must replace it with your own LiteLLM Proxy, Claude-to-OpenAI forwarding proxy, or other community-verified compatible layer address. The official DeepSeek endpoint `https://api.deepseek.com` primarily promotes OpenAI format. The example below uses a placeholder compatible proxy address — **please replace it with a real available proxy address** and use real DeepSeek model IDs (e.g., `deepseek-chat`, `deepseek-reasoner`).

#### 🍏 macOS / Linux Users (Profile Injection)

Open your `~/.zshrc` or `~/.bashrc` and append this configuration to the bottom of the file (**replace proxy address and model with real available values**):

```bash
# =====================================================================
# CLAUDE CODE + DEEPSEEK (via compatible proxy)
# Note: ANTHROPIC_BASE_URL must point to an Anthropic-compatible proxy, not the official DeepSeek endpoint directly
# =====================================================================
# 1. Hijack base gateway routing, pointing to compatible proxy (example address, replace with real proxy)
export ANTHROPIC_BASE_URL=https://your-compatible-proxy.example.com/anthropic

# 2. Inject your DeepSeek key (forwarded by proxy layer)
export ANTHROPIC_AUTH_TOKEN="YOUR_DEEPSEEK_API_KEY_XXXXXXXX"

# 3. Model mapping (must use DeepSeek official real model IDs, [1m] suffix syntax not supported)
export ANTHROPIC_MODEL="deepseek-chat"
export ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-chat"
export ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-chat"

# 4. Route lightweight sub-agent tasks to cost-effective model
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-chat"
export CLAUDE_CODE_SUBAGENT_MODEL="deepseek-chat"

# 5. Increase API timeout if needed
export API_TIMEOUT_MS=600000
```

Save the file and run `source ~/.zshrc` to apply the magic instantly.

#### 🪟 Windows Users (PowerShell Permanent Persistence)

If you operate in a Windows environment via Git Bash or PowerShell, execute the following script to permanently register the user-level system variables:

```powershell
# Note: Replace BASE_URL with a real Anthropic-compatible proxy address
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", "https://your-compatible-proxy.example.com/anthropic", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_AUTH_TOKEN", "YOUR_DEEPSEEK_API_KEY_XXXXXX", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_OPUS_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_SONNET_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("ANTHROPIC_DEFAULT_HAIKU_MODEL", "deepseek-chat", "User")
[System.Environment]::SetEnvironmentVariable("CLAUDE_CODE_SUBAGENT_MODEL", "deepseek-chat", "User")
```

After execution, spawn a completely new PowerShell window for the variables to take effect.

### Step 3: The Cold Start

Navigate into the root directory of any software project and fire the awakening command:

```bash
claude
```

Claude Code will boot up, displaying its slick ASCII animation and initializing its local sandbox filesystem watchers exactly as normal. However, from this moment forward, the raw computing power processing every complex system refactor command you issue is powered entirely by the ultra-efficient DeepSeek architecture!

## Reflections on the Red Lines, Pain Points, and Costs of Core Swapping

While this hacker-style "bait-and-switch" can significantly lower your API token bill, you must soberly acknowledge the friction introduced by cross-vendor spoofing. In high-stakes engineering, watch out for these specific landmines:

1. **Loss of Native Extended Thinking**: Claude Code is intricately tuned to parse the exact formatting of Claude's native `<thinking>` blocks. Even using the compatible endpoint, DeepSeek's internal reasoning chains may be truncated or improperly parsed by the harness. During exceptionally complex, multi-stage architectural reasoning, you may notice occasional semantic drift or "intelligence degradation."
2. **Prompt Caching Overhead**: Claude Code heavily exploits Anthropic's native `cache_control` headers to achieve lightning-fast Time to First Token (TTFT) during massive, codebase-wide sessions. When spoofing the DeepSeek endpoint, if the relay's cache management isn't perfectly seamless, the latency after you press 'Enter' will stretch noticeably as the session history bloats.
3. **The Escape Hatch**: If, during a massive, high-pressure system refactor, you realize the DeepSeek model has fallen into an irrecoverable logic loop regarding a niche framework, don't panic.
   * macOS/Linux (temporary): `unset ANTHROPIC_BASE_URL` — this only affects the current shell; you must also remove the persistent `export` lines from `~/.zshrc` / `~/.bashrc`.
   * macOS/Linux (permanent): Delete the `export` lines added above from `~/.zshrc` / `~/.bashrc` and run `source ~/.zshrc`.
   * Windows: Execute `[System.Environment]::SetEnvironmentVariable("ANTHROPIC_BASE_URL", $null, "User")` to delete the user-level variable, and remove the other related variables from the System Environment Variables settings panel, then restart your terminal. Claude Code will instantly revert to its true form, seamlessly reconnecting to Anthropic's premium, high-speed servers.

DeepSeek's raw intelligence might occasionally trail Anthropic's flagship models, but it is undeniably, spectacularly cheap. This is the exact configuration the author uses at home as a backup. When the main tool hits its plan limits, this Claude Code + DeepSeek combo steps in.
