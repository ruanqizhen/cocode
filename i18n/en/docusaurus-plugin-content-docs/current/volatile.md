# Volatile Information Table (2026-12 Edition)

> "Time flows on like a river, never stopping day or night." — *The Analects*

This page is the book's "best-before label."

The main text is about method: context, constitutions, planning, testing, review, cost, harness, loops. Method changes slowly. This page holds the things that change fast: model names, tool names, ownership, billing models, protocol versions. They expire within months, so they are gathered here; the main text talks about tiers and principles, and points to this page for specific names.

**Verified: 2026-12-13. The official vendor sites are authoritative; this page is planned to be updated quarterly.** If you are reading this after March 2027, assume the names and prices below have already changed, and check the official sites first.

## Model Tiers (2026-12)

A 1M-token context window is now standard across vendors, no longer any one company's exclusive selling point. Choose by tier first, then by specific model:

| Tier | Representative models (2026-12) | Typical use |
| --- | --- | --- |
| Flagship | Claude Fable 5.2, GPT-6.2 Astra, Gemini 4 Carbon | The hardest tasks, long-running agents, critical review |
| Mainstream | Claude Opus 5.5, GPT-6.2 Sol, Gemini 4 Neon | The workhorse model for daily development |
| Fast | Claude Sonnet 5.5 / Haiku 5.5, Gemini 4 Hydrogen | High-frequency small tasks, subagents, batch processing |
| Value API | DeepSeek `deepseek-flash` (DeepSeek-V4.1-Flash), `deepseek-v4-pro` (DeepSeek-V4-Pro) | High-volume calls, cost-sensitive pipelines |
| Open weights | The Kimi, Qwen, GLM, and DeepSeek families, among others | Self-hosting, privacy-sensitive work, local runs |

DeepSeek API reference prices (verified 2026-12; peak/off-peak pricing applies, off-peak at half the peak rate; USD per million tokens):

| Model ID | Input (off-peak–peak) | Output (off-peak–peak) |
| --- | --- | --- |
| `deepseek-flash` | 0.15–0.30 | 0.60–1.20 |
| `deepseek-v4-pro` | 0.66–1.32 | 1.98–3.96 |

Prices are the most volatile information in this book; the figures above are for order-of-magnitude reference only — check the official pricing page before committing. For how to compare prices without being misled by unit price, see cost per solved task in the *Evals* chapter.

## Tool Names and Ownership (2026-12)

2026 was a big year for tool renames and acquisitions. If the main text uses an old name, cross-check it here:

| Old name / change | Current status (2026-12) | Date |
| --- | --- | --- |
| Cursor | Renamed Grok Build (after SpaceX/xAI acquired Anysphere); the old Pro plan is closed to new users, and third-party models are billed separately | 2026-11-30 |
| Windsurf | Renamed Devin Desktop (under Cognition); Cascade is now legacy | 2026-06-02 |
| Gemini CLI (consumer) | Discontinued; moved to Antigravity CLI; enterprise/API-key use remains | 2026-06-18 |
| Jules | Read-only, shutting down; successor is Antigravity | Shuts down 2026-12-31 |
| Antigravity | Now at 2.0: a platform spanning desktop app + IDE + CLI + SDK | 2026-05-19 |

One-line positioning of the main current tools (2026-12):

- **Claude Code**: Anthropic's coding agent; started in the terminal, now spanning desktop, IDE, web, and background sessions.
- **Codex**: OpenAI's coding agent, spanning terminal, desktop, and cloud execution.
- **GitHub Copilot**: GitHub's coding assistant, IDE-embedded and cloud agent in parallel; billing has moved to token-based AI Credits.
- **Antigravity**: Google's multi-agent platform (see table above).
- **Grok Build / Devin Desktop**: the new forms of the former Cursor / Windsurf (see table above).
- **OpenCode, Pi**: open-source, model-agnostic harnesses; bring your own API key (BYOK) and connect any model.
- **Amp**: a cloud-agent form factor, emphasizing model routing and team collaboration.

## Billing Models

Names change; billing models come in only a few kinds. Recognizing the model matters more than remembering the price:

- **Subscription quota**: a monthly fee buys a fixed usage window (resetting weekly or every few hours); exceed it and you wait for the reset or get throttled.
- **Credits**: a subscription or prepayment converts into credits, deducted by actual token consumption; stronger models drain them faster.
- **Metered API**: priced separately by input/output tokens, with cache hits usually at a lower rate; suited to self-built pipelines.
- **BYOK** (bring your own key): the tool itself is free or cheap, and model costs go through your own API bill; most open-source harnesses work this way.
- **Peak/off-peak pricing**: the same model costs more at peak hours and less off-peak (see the DeepSeek table above); batch jobs can be shifted to off-peak.

## Protocol and Standard Versions

- **MCP** (Model Context Protocol): the current specification is the **2026-07-28 revision** — the protocol is now stateless (the initialize handshake and sessions are removed), `server/discover` was added, Tasks moved out of the core into an extension, and Roots/Sampling/Logging are deprecated. Governance moved from Anthropic to the Linux Foundation's Agentic AI Foundation (donated 2025-12).
- **Agent Skills**: now an open standard; joined the Agentic AI Foundation on 2026-10-22.
- **AGENTS.md**: the cross-tool project-rules file format, stewarded by the Agentic AI Foundation; mainstream tools now generally read it.
- **A2A** (Agent-to-Agent): the protocol for communication between agents; reached version 1.0 in 2026 and later joined the Agentic AI Foundation.
- **Agent Plugins**: a packaging format bundling Skills and MCP servers for distribution; emerged in late 2026 and still evolving.

## Retirement List

Things that will simply error out if you follow an old tutorial, gathered in one place:

| Retired | Retired on | Replacement |
| --- | --- | --- |
| DeepSeek model IDs `deepseek-chat`, `deepseek-reasoner` | 2026-07-24 | `deepseek-flash` / `deepseek-v4-pro`, using the thinking-mode switch to toggle reasoning |
| The single-file `.cursorrules` | Marked legacy | Use `AGENTS.md` across tools; tool-specific rules go in each tool's own location (e.g. `.cursor/rules/*.mdc`, `CLAUDE.md`) |
| Gemini CLI (consumer) | 2026-06-18 | Antigravity CLI |
| Jules | Shuts down 2026-12-31 | Antigravity |

---

*This page was verified on 2026-12-13 and is planned to be updated quarterly. When a name, price, or version does not match, trust the official site first, then come back and fix this page — that is exactly what it is for: letting expiration expire only one page.*
