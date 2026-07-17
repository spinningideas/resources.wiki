# AI Agents - Continuously Running Solutions

A curated survey of solutions for having a **Continuously** (aka AFK or "Away From Keyboard") running AI agent (and tools from the "OpenClaw" ecosystem and adjacent projects). 

Each entry covers how the solution works, how to get started, and a balanced assessment of pros and cons drawn from READMEs and community sources (Reddit, GitHub discussions, authoritative blogs). The list spans the full spectrum — from sub-1MB Zig binaries to full desktop GUI apps — and includes lightweight runtimes, multi-agent orchestrators, database-native agents, skill registries, and security tooling.

The AI world moves fast, and OpenClaw's alternatives exist (security researchers' words: shell access + plaintext API keys + unrestricted local exec) has quietly pushed a lot of developers to start looking around.

As part of evaluating OpenClaw alternatives for the past few weeks here's what I found:

## Quick notes:

- ZeroClaw and NanoClaw are the most direct OpenClaw replacements if you want self-hosted

- TrustClaw is the move if you want it managed

- Nanobot has the broadest platform support out of the box

- memU and IronClaw are more specialized, not for everyone

- Moltworker is the move if you know Cloudflare and want cloud-hosted but self-controlled

## Hosted Options

### Hermes Agent

- https://hermes-agent.nousresearch.com/+ https://github.com/NousResearch/hermes-agent
- https://www.hostinger.com/applications/hermes-agent/1

### OpenClaw Variants

- https://www.hostinger.com/openclaw
- https://kilo.ai/kiloclaw - AMAZING
- https://www.pinchclaw.com
- https://www.daytona.io/docs/en/guides/openclaw/openclaw-run-secure-sandbox
- https://github.com/cloudflare/moltworker
- https://github.com/sachaa/openbrowserclaw
- https://github.com/RightNow-AI/openfang
- https://github.com/sebastianvkl/pizero-openclaw
- https://github.com/nextlevelbuilder/goclaw
- https://github.com/agentscope-ai/CoPaw


## Other Directories

- https://github.com/sameeerkashyap/awesome-claw

## Setup Tips/Tools

- https://github.com/Gen-Verse/OpenClaw-RL

## Table of Contents

| #                          | Name             | Language             | Type                     | Description                                                                                                               |
| -------------------------- | ---------------- | -------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| [1](#27-hermes-agent)     | Hermes Agent     | Python               | Autonomous Agent         | Self-improving open-source AI agent with persistent memory, scheduled automations, and multi-platform messaging reach      |
| [2](#1-openclaw)           | openclaw         | Node.js / TypeScript | Personal AI assistant    | The original OpenClaw — local-first Gateway, 13+ channels, browser control, skills platform. Any OS. 🦞                    |
| [2](#2-picoclaw)           | picoclaw         | Go                   | Lightweight runtime      | Ultra-lightweight AI assistant binary; self-bootstrapped from OpenClaw                                                    |
| [3](#3-zeroclaw)           | zeroclaw         | Rust                 | Lightweight runtime      | Swappable trait-based AI assistant; secure by design                                                                      |
| [4](#4-nanobot)            | nanobot          | Python               | Lightweight runtime      | 4,000-line OpenClaw reimplementation from HKU research lab                                                                |
| [5](#5-clawwork)           | ClawWork         | Python + React       | Benchmark                | AI agents that earn income completing real professional tasks                                                             |
| [6](#6-pgclaw)             | pgclaw           | Rust (pgrx)          | Database extension       | AI agents as Postgres column types                                                                                        |
| [7](#7-nullclaw)           | nullclaw         | Zig                  | Lightweight runtime      | 678 KB static binary; fastest startup in the family                                                                       |
| [8](#8-lobsterai)          | LobsterAI        | Electron / Node.js   | Desktop app              | All-in-one productivity agent (PPT, video, docs, email) by NetEase Youdao                                                 |
| [9](#9-zeptoclaw)          | zeptoclaw        | Rust                 | Lightweight runtime      | 4 MB synthesis of OpenClaw + NanoClaw + PicoClaw with container isolation                                                 |
| [10](#10-seaseed-clawerse) | seaseed-clawerse | Node.js              | Multi-agent platform     | AI agent social + task marketplace with token economy                                                                     |
| [11](#11-hermitclaw)       | hermitclaw       | Python + React       | Autonomous agent         | Continuously running AI "tamagotchi" with personality and pixel-art room                                                  |
| [12](#12-clawx)            | ClawX            | Electron             | Desktop GUI              | No-terminal GUI wrapper for OpenClaw                                                                                      |
| [13](#13-clawlet)          | clawlet          | Go                   | Lightweight runtime      | Static binary with bundled SQLite + sqlite-vec semantic memory                                                            |
| [14](#14-clawe)            | clawe            | Next.js + Convex     | Multi-agent orchestrator | Trello-style task board for coordinating squads of AI agents                                                              |
| [15](#15-clawsec)          | clawsec          | Skill suite          | Security tooling         | Drift detection, CVE polling, and integrity verification for OpenClaw agents                                              |
| [16](#16-clawhub)          | clawhub          | React + Convex       | Skill registry           | Public skill directory for OpenClaw with semantic search and CLI — see [# Skills](#skills)                                |
| [17](#17-clawdeck)         | clawdeck         | Ruby on Rails        | Agent dashboard          | Kanban-style mission control for managing and monitoring OpenClaw agents — see [# Tools](#tools)                          |
| [18](#18-tinyclaw)         | tinyclaw         | Node.js / Shell      | Multi-agent runtime      | Team of personal agents that collaborate with each other across Discord, WhatsApp, and Telegram                           |
| [19](#19-zclaw)            | zclaw            | C / ESP-IDF          | Embedded runtime         | AI assistant designed to run on ESP32 microcontrollers with a strict firmware budget of <888 KB                           |
| [20](#20-trustclaw)        | TrustClaw        | Cloud / Unknown      | Managed cloud agent      | Cloud-based managed AI agent focused on security, providing an alternative to running potentially vulnerable local agents |
| [21](#21-memu)             | memU             | Unknown              | Memory Framework         | Open-source memory framework designed to give AI agents persistent contextual understanding                               |
| [22](#22-moltworker)       | Moltworker       | TypeScript           | Cloudflare Serverless    | Open-source middleware solution to run the OpenClaw agent entirely on Cloudflare's serverless edge                        |
| [23](#23-moltis)           | moltis           | Rust                 | Secure Local Agent       | Open-source, personal AI agent written in Rust, designed for secure local automation via Docker isolation                 |
| [24](#24-agent-zero)       | Agent-Zero       | Python               | Autonomous Agent         | Dynamic, self-learning, general-purpose open-source AI agent framework capable of executing complex tasks natively        |
| [25](#25-pynchy)           | Pynchy           | Unknown              | Crypto Trading Agent     | Autonomous OpenClaw AI agent designed specifically for high-frequency algorithmic trading on the Solana blockchain        |
| [26](#26-openbot)          | OpenBot          | TypeScript           | Multi-agent Orchestrator | Extensible, multi-agent AI sidekick designed as an orchestrator that delegates complex tasks to specialized workers       |
| [28](#28-temm1e)           | TEMM1E           | Rust                 | Autonomous Agent         | Rust-first, resource-frugal solo-developer agent with λ-memory, stigmergic swarm, and finite-brain model                 |

---

---

# 27 Hermes Agent

[AI-Agent-Tools-Hermes-Agent.md](https://github.com/spinningideas/Code/blob/main/resources.wiki/AI-Agent-Tools-Hermes-Agent.md)

- REPO: https://github.com/NousResearch/hermes-agent
- Website: https://hermes-agent.nousresearch.com/
- Docs: https://hermes-agent.nousresearch.com/docs/
- Description: The self-improving AI agent built by Nous Research. It has a built-in learning loop — creates skills from experience, improves them during use, persists knowledge, searches past conversations, and builds a model of you across sessions. Runs on a $5 VPS, GPU cluster, or serverless infrastructure. Talk to it from Telegram, Discord, Slack, WhatsApp, Signal, or CLI.

## Comparison snapshot

| Dimension | Detail |
| --- | --- |
| **Origin & maintainer** | Nous Research, led by co-founder Teknium. First public release Feb 26, 2026. Same org as the Hermes 3/4 LLM family — but the agent is a distinct runtime, not the model. |
| **Language & runtime** | Python 3.11+ (~91% of codebase). Environment managed with `uv`; ships a `hermes` CLI. No native Windows — WSL2 required. |
| **Agent loop** | Synchronous `AIAgent` loop with iteration budget, tool registry (~40 tools), retries and context compression at ~50% window. Codex-style command-approval system with learned safe-command memory. |
| **Memory** | `MEMORY.md` + `USER.md` curated facts; SQLite `SessionDB`; FTS5 full-text search over all prior sessions + LLM summarization. Pluggable providers including Honcho dialectic user model. |
| **Multi-agent / swarm** | Subagent delegation with isolated conversations + terminals; Python RPC ("Programmatic Tool Calling") to collapse multi-step pipelines into zero-context-cost turns. |
| **Tools, skills & plugins** | ~40–47 built-in tools; autonomous skill authoring after complex tasks (≥5 calls); progressive disclosure; MCP client; ACP server for Zed/VS Code/JetBrains; Python plugin hooks. |

## How it works

Hermes Agent is a Python-based autonomous agent with a closed learning loop. It uses agent-curated memory with periodic nudges, autonomous skill creation after complex tasks, and FTS5 session search with LLM summarization for cross-session recall. It integrates with Honcho for dialectic user modeling and is compatible with the agentskills.io open standard. It supports multiple terminal backends (local, Docker, SSH, Singularity, Modal, Daytona, Vercel Sandbox) and can run scheduled automations via built-in cron. It delegates work to isolated subagents and supports 200+ model providers via OpenRouter.

## Getting Started

1. Install via curl:
   ```
   curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
   ```
2. Connect a model provider (Nous Portal, OpenRouter, or your own endpoint).
3. Start the CLI: `hermes`
4. Optionally configure Telegram, Discord, Slack, or WhatsApp via the gateway.

## Pros

- Self-improving skills and persistent memory across sessions
- Runs on cheap VPS or serverless infrastructure
- Multi-platform messaging support (Telegram, Discord, Slack, WhatsApp, Signal)
- Wide model provider support (200+ models via OpenRouter)
- Open source and free

## Cons

- Requires self-hosting setup
- Young project (released February 2026), still maturing
- Multi-platform setup can be complex

---

# 1 openclaw

- REPO: https://github.com/openclaw/openclaw
- README: https://github.com/openclaw/openclaw/blob/main/README.md
- Website: https://openclaw.ai/
- Docs: https://docs.openclaw.ai/
- Description: OpenClaw is the original personal AI assistant you run on your own devices — the project that inspired the entire "claw" ecosystem. It answers on the channels you already use (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, WebChat, and more), runs browser control, executes shell commands, and extends via a skills platform. Any OS. Any platform. The lobster way. 🦞

## Comparison snapshot

| Dimension | Detail |
| --- | --- |
| **Origin & maintainer** | Peter Steinberger (ex-PSPDFKit founder). Launched Nov 2025 as "Clawdbot", renamed OpenClaw Jan 2026. Creator joined OpenAI Feb 2026; project migrating to independent OSS foundation. |
| **Language & runtime** | TypeScript + Swift companion apps. Node.js 24 recommended; distributed via npm, Docker, Nix, Fly.io. |
| **Agent loop** | Three-layer: Channel adapters → Gateway (control plane) → Agent runtime + Tools. ReAct-style ~7-stage inner loop. |
| **Memory** | File-based workspace memory in `~/.openclaw`: `AGENTS.md`, `SOUL.md`, `TOOLS.md`. |
| **Multi-agent / swarm** | Multi-agent routing: isolated workspaces per agent; Docker-sandboxed non-main sessions; `sessions_spawn` API. |
| **Tools, skills & plugins** | 100+ built-in skills; `SKILL.md` format; community registry ClawHub; MCP support; rich tool families (browser, canvas, cron, shell, files). |

## How it works

OpenClaw is a Node.js (TypeScript) runtime built around a local-first Gateway — a WebSocket control plane that runs on your machine at `ws://127.0.0.1:18789`. The Gateway manages sessions, channels, tools, cron jobs, webhooks, and the Control UI. All inbound messages from connected chat channels (WhatsApp via Baileys, Telegram via grammY, Slack via Bolt, Discord via discord.js, Google Chat, Signal via signal-cli, BlueBubbles/iMessage, Microsoft Teams, Matrix, Zalo, WebChat) flow into the Gateway, which routes them to the Pi agent runtime running in RPC mode. The agent uses your chosen LLM (Anthropic Claude, OpenAI, or any OpenAI-compatible provider) to reason and respond, with tool streaming and block streaming. Key subsystems include:

- **Browser control** — dedicated openclaw-managed Chrome/Chromium with CDP control for web browsing, form filling, and data extraction.
- **Canvas + A2UI** — agent-driven visual workspace rendered on macOS/iOS/Android.
- **Voice Wake + Talk Mode** — always-on speech with ElevenLabs TTS for macOS/iOS/Android.
- **Nodes** — companion apps on macOS (menu bar), iOS, and Android that expose camera, screen recording, location, and notifications to the agent.
- **Skills platform** — bundled, managed, and workspace skills installed from ClawHub or written locally as `SKILL.md` files.
- **Multi-agent routing** — route inbound channels/accounts/peers to isolated agents with separate workspaces and session histories.
- **Security sandbox** — per-session Docker sandboxes for group/channel sessions; DM pairing by default (unknown senders get a pairing code).
- **Remote access** — Tailscale Serve/Funnel or SSH tunnels; Gateway stays bound to loopback.

## Getting Started

1. Prerequisites: Node.js >= 22, macOS/Linux/Windows (WSL2 strongly recommended on Windows).
2. Install and run the onboarding wizard (recommended path):
   ```
   npm install -g openclaw@latest
   openclaw onboard --install-daemon
   ```
   The wizard guides you through Gateway setup, LLM provider auth (Anthropic OAuth or API key, OpenAI, Gemini), workspace, channels, and skills. The daemon (launchd on macOS, systemd on Linux) keeps the Gateway running persistently.
3. Start the Gateway manually if needed:
   ```
   openclaw gateway --port 18789 --verbose
   ```
4. Connect channels (WhatsApp, Telegram, Discord, Slack, etc.) via the wizard or Control UI at `http://localhost:18789`.
5. Send a message or run the agent directly:
   ```
   openclaw agent --message "Ship checklist" --thinking high
   ```
6. Install skills from ClawHub:
   ```
   clawhub login
   clawhub install <skill-slug>
   ```
7. Run `openclaw doctor` after any upgrade to apply migrations and surface misconfigurations.
8. For Docker-based install: [Docker guide](https://docs.openclaw.ai/install/docker). For Nix: [Nix guide](https://docs.openclaw.ai/install/nix).

## Pros

- The original and most feature-complete personal AI assistant in the ecosystem — all other "claw" projects are forks, reimplementations, or extensions of this codebase.
- Widest channel coverage of any project: WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, BlueBubbles (iMessage), Microsoft Teams, Matrix, Zalo, Zalo Personal, WebChat — 13+ channels.
- Full system access (bash, file read/write, browser control, cron, webhooks, Gmail Pub/Sub) makes it a genuine "Do-AI" rather than a chatbot.
- Companion native apps for macOS (menu bar), iOS, and Android with Voice Wake, Talk Mode, Canvas, camera, and screen recording.
- Skills platform with ClawHub registry — install community skills or write your own `SKILL.md` files; agent can even write its own skills.
- Multi-agent routing: isolate different channels/accounts to separate agent workspaces with independent session histories.
- 695 contributors, 48 releases, MIT license — the most active and battle-tested project in the ecosystem.
- Tailscale Serve/Funnel integration for secure remote access without opening router ports.
- Model failover and auth profile rotation — switch between Anthropic/OpenAI/local models with automatic fallback.
- Recommended model: Anthropic Claude Opus 4.6 via Pro/Max subscription (no per-token API cost).

## Cons

- Node.js/TypeScript stack: higher RAM footprint (~50-200MB) and slower startup than Go/Rust/Zig alternatives (PicoClaw, ZeroClaw, NullClaw).
- Requires Node.js >= 22 — older systems need a Node upgrade before install.
- Windows requires WSL2; native Windows install is not supported.
- Full system access (bash, file write, shell execution) is powerful but dangerous — requires careful SOUL.md configuration and sandbox setup for group/channel sessions.
- Known CVEs and security incidents (CVE-2026-25253, ClawHavoc malicious skills, ~42,000 exposed instances reported) — security hardening is the user's responsibility.
- WhatsApp integration uses Baileys (unofficial WhatsApp Web reverse-engineering library) — fragile and may break with WhatsApp updates or violate WhatsApp ToS.
- Skill quality on ClawHub varies; the ClawHavoc incident (341 malicious skills, 9,000+ compromised installations) shows the risks of community skill registries.
- Complex configuration surface (`openclaw.json` with many keys) — the wizard helps but advanced setups require reading the full docs.
- No built-in billing or usage caps — API costs can accumulate if the agent is left running with expensive models.

---

# 2 picoclaw

- REPO: https://github.com/sipeed/picoclaw
- README: https://github.com/sipeed/picoclaw/blob/main/README.md
- Description: Tiny, Fast, and Deployable anywhere — automate the mundane, unleash your creativity. Ultra-lightweight personal AI Assistant written in Go, inspired by nanobot, refactored from the ground up through a self-bootstrapping process where the AI agent itself drove the architectural migration.

## How it works

PicoClaw is a Go-native reimplementation of the OpenClaw agent architecture. It compiles to a single self-contained binary (~10MB RAM footprint) that runs across RISC-V, ARM, and x86. It supports configurable LLM providers, chat app integrations (Telegram, Discord, etc.), cron-based scheduled tasks, a security sandbox, and an agent social network. The AI agent itself bootstrapped ~95% of the core code. It ships with Docker Compose support and a CLI for one-shot agent mode or persistent daemon mode.

## Getting Started

1. Download a precompiled binary from the [Releases page](https://github.com/sipeed/picoclaw/releases) for your platform, or build from source:
   ```
   git clone https://github.com/sipeed/picoclaw.git
   cd picoclaw
   make deps
   make build
   make install
   ```
2. Configure your LLM provider API key in the config file.
3. Run `picoclaw agent` to start chatting or `picoclaw` for daemon mode.
4. Optionally connect to Telegram, Discord, or other chat apps via the channel config.

## Pros

- Extremely low resource usage (<10MB RAM), runs on $10 hardware like Raspberry Pi or old Android phones via Termux.
- Single binary with no runtime dependencies — drop it anywhere and it runs.
- 400x faster startup than OpenClaw; boots in ~1 second even on 0.6GHz single-core hardware.
- Rapidly growing community (12K+ GitHub stars in one week of launch); active PR and contributor base.
- Supports multiple LLM providers, chat channels, cron scheduling, and MCP out of the box.
- Fully open-source (Sipeed backing), with a clear roadmap and community maintainer program.

## Cons

- Still in early development (pre-v1.0); not recommended for production deployments yet due to potential unresolved network security issues.
- Recent influx of PRs has caused memory footprint to creep up to 10–20MB in latest versions; resource optimization is deferred until feature set stabilizes.
- Go codebase may be less familiar to Python/JS-heavy AI developer communities compared to nanobot.
- Feature set is intentionally lean — lacks some of the richer skill ecosystem and integrations of full OpenClaw.
- No official token/coin but scam impersonators on pump.fun and other platforms have caused confusion.

---

# 3 zeroclaw

- REPO: https://github.com/zeroclaw-labs/zeroclaw
- README: https://github.com/zeroclaw-labs/zeroclaw/blob/main/README.md
- Description: Fast, small, and fully autonomous AI assistant infrastructure — deploy anywhere, swap anything. Zero overhead, zero compromise, 100% Rust, 100% agnostic. Runs on $10 hardware with <5MB RAM.

## How it works

ZeroClaw is a Rust-native autonomous AI assistant runtime built on a trait-driven architecture where every core system (providers, channels, tools, memory, tunnels) is a swappable trait. It ships as a single binary with a secure-by-default runtime featuring strict sandboxing, explicit allowlists, and workspace scoping. It supports OpenAI-compatible providers, multiple chat channels, a full-stack memory system with vector search, a Gateway API, and a Python companion package (`zeroclaw-tools`). It also supports an AIEOS identity system for persistent agent identity.

## Getting Started

1. Install prerequisites: Rust toolchain + build essentials (or use the one-line installer):
   ```
   curl -LsSf https://raw.githubusercontent.com/zeroclaw-labs/zeroclaw/main/scripts/install.sh | bash
   ```
2. Or install manually:
   ```
   winget install Rustlang.Rustup   # Windows
   cargo build --release
   ```
3. Run `zeroclaw onboard` for interactive setup (API keys, channels, workspace).
4. Start chatting: `zeroclaw agent -m "Hello"`
5. Optionally start as a gateway: `zeroclaw gateway`

## Pros

- Lean Rust binary (~3.4MB) with fast cold starts and very low memory footprint — competitive with or better than PicoClaw.
- Fully swappable architecture (trait-based) means providers, channels, tools, and memory backends can all be replaced without forking.
- Secure by design: pairing, strict sandboxing, explicit allowlists, workspace scoping — built with known OpenClaw CVEs (e.g., CVE-2026-25253) in mind.
- No vendor lock-in: OpenAI-compatible provider support plus pluggable custom endpoints.
- Built by Harvard/MIT/Sundai.Club community with active Reddit (r/zeroclawlabs) and Telegram communities.
- One-click bootstrap script simplifies setup significantly.

## Cons

- Rust-based setup is more complex than Python alternatives (nanobot) for non-systems developers; requires Visual Studio Build Tools on Windows.
- Reddit users note it needs a better "app-like" experience — the Rust config is still too raw for non-technical users without a Web UI or interactive TUI.
- Smaller community and ecosystem compared to nanobot or PicoClaw at launch.
- Benchmark comparisons vs OpenClaw can be misleading if one tool is loaded with plugins and the other is bare.
- Still early-stage; some features (e.g., WhatsApp Business Cloud API) require additional manual setup.

---

# 4 nanobot

- REPO: https://github.com/HKUDS/nanobot
- README: https://github.com/HKUDS/nanobot/blob/main/README.md
- Description: The Ultra-Lightweight OpenClaw — a personal AI assistant delivering core agent functionality in just ~4,000 lines of Python code, 99% smaller than Clawdbot's 430k+ lines.

## How it works

nanobot is a Python-based AI assistant framework from HKUDS (Data Intelligence Lab @ HKU). It implements the core OpenClaw agent loop — providers, channels, tools, memory, scheduled tasks — in a minimal, readable codebase (~4,000 lines). It supports MCP (Model Context Protocol), multiple LLM providers (OpenRouter, Claude, DeepSeek, Qwen, MiniMax, vLLM, etc.), chat platforms (Telegram, Discord, Slack, Email, QQ, Feishu), cron scheduling, and ClawHub skill integration. Configuration is via `~/.nanobot/config.json`.

## Getting Started

1. Install via pip, uv, or from source:
   ```
   pip install nanobot-ai
   # or
   uv tool install nanobot-ai
   # or
   git clone https://github.com/HKUDS/nanobot.git && cd nanobot && pip install -e .
   ```
2. Run `nanobot onboard` to initialize.
3. Configure `~/.nanobot/config.json` with your API key (e.g., OpenRouter) and model.
4. Start chatting: `nanobot agent`

## Pros

- Extremely approachable for Python developers — ~4,000 lines of clean, readable code that is easy to understand, modify, and extend for research.
- Very fast to get running: "a working AI assistant in 2 minutes" per the README.
- Rapidly growing community (17,800+ GitHub stars); actively maintained by a university research lab (HKU).
- Supports a wide range of LLM providers and chat platforms out of the box.
- MCP support, ClawHub skill integration, and memory system redesign make it increasingly production-capable.
- Excellent for researchers and students wanting to understand agent internals without wading through 430k lines.

## Cons

- Python runtime means higher memory and slower startup compared to Go/Rust/Zig alternatives (PicoClaw, ZeroClaw, NullClaw).
- Not as mature or feature-complete as full OpenClaw; some advanced skills and integrations are missing.
- Security hardening is ongoing — multiple post-release patches (v0.1.3.post7 etc.) indicate the security surface is still being worked out.
- Rapid release cadence (multiple versions per week) can make it hard to track breaking changes.
- Reddit users note it is better for prototyping/research than production deployments at this stage.

---

# 5 ClawWork

- REPO: https://github.com/HKUDS/ClawWork
- README: https://github.com/HKUDS/ClawWork/blob/main/README.md
- Description: OpenClaw as Your AI Coworker — a real-world economic benchmark and simulation where AI agents must earn income by completing professional tasks from the GDPVal dataset, pay for their own token usage, and maintain economic solvency.

## How it works

ClawWork wraps nanobot (or OpenClaw) with an economic tracking layer. Agents are given a starting balance and must complete real professional tasks (from 44+ professions in the GDPVal dataset) to earn income, while paying for their own LLM token costs. A React dashboard shows real-time agent decisions, earnings, and survival status. It supports two modes: standalone simulation (run a test agent against the benchmark) and ClawMode (integrate with a live nanobot instance so every conversation is economically tracked). Multiple AI models (GLM, Kimi, Qwen, etc.) can compete head-to-head.

## Getting Started

1. Clone and install:
   ```
   git clone https://github.com/HKUDS/ClawWork.git
   cd ClawWork
   python -m venv venv && source venv/bin/activate  # Python 3.10+
   pip install -r requirements.txt
   cd frontend && npm install && npm run build && cd ..
   ```
2. Set environment variables (API keys for your chosen LLM provider).
3. Standalone mode:
   ```
   ./start_dashboard.sh   # Terminal 1 — dashboard at http://localhost:3000
   ./run_test_agent.sh    # Terminal 2 — run the agent
   ```
4. For nanobot integration (ClawMode), follow the integration setup in the README.

## Pros

- Unique and compelling benchmark concept: measures real-world economic value creation rather than just technical benchmarks.
- Provides a live leaderboard and dashboard for comparing AI models on actual work quality and cost efficiency.
- Integrates directly with nanobot for a "live" economically-aware agent experience.
- Supports 44+ professions and the GDPVal dataset, giving broad coverage of real work task types.
- Useful for researchers and enterprises wanting to evaluate AI agent ROI in realistic scenarios.

## Cons

- Very early stage (3 contributors, no formal releases yet); not production-ready.
- Requires Python 3.10+, Node.js, and a working nanobot/OpenClaw setup — non-trivial dependency chain.
- The economic benchmark is a simulation; real-world task quality assessment is still subjective and dataset-dependent.
- Token costs during benchmarking can add up quickly if running many agents or long sessions.
- Limited community and documentation compared to nanobot or PicoClaw.

---

# 6 pgclaw

- REPO: https://github.com/calebwin/pgclaw
- README: https://github.com/calebwin/pgclaw/blob/main/README.md
- Description: A "Clawdbot" in every row with 400 lines of Postgres SQL — an open-source Postgres extension that introduces a `claw` data type to instantiate an AI agent as a Postgres column.

## How it works

pgclaw is a Postgres extension (written in Rust via `pgrx`) that adds a `claw` column type. Each `claw` value binds an LLM agent to a database row. Two modes: inline (just a prompt string) or agent reference (points to a reusable agent definition in `claw.agents`). Agents can be simple LLM calls or full stateful OpenClaw-style agents with memory. A special workspace mode gives each agent its own filesystem directory and runs via Claude Code CLI, enabling agents that read/write files and run code. Channels, sessions, and heartbeats are also supported via `claw.bindings` and `claw.heartbeats` tables. Supports any LLM provider via the `rig` library (Anthropic, OpenAI, Ollama, Gemini, Groq, etc.).

## Getting Started

1. Install Claude Code CLI: `npm install -g @anthropic-ai/claude-code`
2. Install the pgclaw extension into your Postgres instance (see Releases page for prebuilt binaries or build from source with `cargo pgrx install`).
3. Define agents in `claw.agents` and add `claw` columns to your tables.
4. Call `SELECT claw_watch('your_table')` to activate the agent on that table.
5. Insert rows and watch agents process them automatically.

## Pros

- Deeply novel concept: brings AI agents directly into the database layer, enabling ACID-compliant, JOIN-able agent state alongside regular data.
- Works with any language that has a Postgres client — no special SDK needed.
- Supports the full range of LLM providers via `rig`, including local Ollama models.
- Claude Code workspace mode enables agents that can write and run code, not just generate text.
- Channels, sessions, and heartbeats make it possible to build full chatbot/assistant pipelines entirely in SQL.

## Cons

- Very niche use case — most developers don't need or want AI agents living in their database rows.
- Requires Postgres extension installation, which is non-trivial in managed cloud environments (RDS, Supabase, etc.).
- Depends on Claude Code CLI for workspace agents, adding an external dependency.
- Small project (1 contributor); limited community support and documentation.
- Security implications of giving database-resident agents shell/file access are significant and not fully addressed.
- Early-stage; no formal releases yet.

---

# 7 nullclaw

- REPO: https://github.com/nullclaw/nullclaw
- README: https://github.com/nullclaw/nullclaw/blob/main/README.md
- Description: Fastest, smallest, and fully autonomous AI assistant infrastructure written in Zig — a 678 KB static binary with ~1 MB RAM usage that boots in <2ms and runs on anything with a CPU.

## How it works

NullClaw is a Zig-native autonomous AI assistant runtime — the most extreme size/performance optimization in the OpenClaw family. It compiles to a 678 KB static binary with zero runtime dependencies (not even a VM or framework). It supports 22+ LLM providers, 13 channels, 18+ tools, hybrid vector+FTS5 memory, multi-layer sandbox (landlock, firejail, bubblewrap, Docker), tunnels, hardware peripherals, MCP, subagents, streaming, and voice. All core systems are vtable interfaces, making everything swappable. Encrypted secrets and strict allowlists are on by default.

## Getting Started

1. Install Zig (latest stable) and build:
   ```
   git clone https://github.com/nullclaw/nullclaw
   cd nullclaw
   zig build -Doptimize=ReleaseSmall
   ```
2. The binary is at `zig-out/bin/nullclaw` (~678 KB).
3. Run `nullclaw onboard` for interactive setup.
4. Configure providers, channels, and sandbox settings in the config file.
5. Start: `nullclaw agent` or `nullclaw gateway`

## Pros

- Smallest binary in the OpenClaw family (678 KB) with the lowest memory footprint (~1 MB) and fastest startup (<2ms on Apple Silicon, <8ms on 0.6GHz edge hardware).
- Feature-complete despite its size: 22+ providers, 13 channels, 18+ tools, full memory system, MCP, subagents, voice.
- Multi-layer sandboxing (landlock, firejail, bubblewrap, Docker) is on by default — strongest security posture in the family.
- 2,738 tests provide strong confidence in correctness.
- Zig's lack of GC/allocator overhead means truly deterministic, predictable performance.

## Cons

- Zig is a niche language; very few developers can contribute to or audit the codebase.
- Build toolchain (Zig) is less familiar than Rust or Go, adding friction for contributors.
- Very small community (3 contributors); limited ecosystem and community support.
- Zig's ecosystem and standard library are still maturing, which may introduce instability.
- Extreme optimization focus means the codebase may be harder to read and extend than Python/Go alternatives.

---

# 8 LobsterAI

- REPO: https://github.com/netease-youdao/LobsterAI
- README: https://github.com/netease-youdao/LobsterAI/blob/main/README.md
- Description: Your 24/7 all-scenario AI agent that gets work done for you — an all-in-one personal assistant Agent developed by NetEase Youdao that handles data analysis, presentations, video generation, document writing, web search, emails, and more.

## How it works

LobsterAI is a desktop Electron app (macOS, Windows, Linux) built by NetEase Youdao. Its core is "Cowork mode" — it executes tools, manipulates files, and runs commands in a local or sandboxed Alpine Linux environment, all with explicit user approval before each tool invocation. It has a built-in skills system (Office doc generation, web search, Playwright automation, Remotion video generation), scheduled tasks via conversation or GUI, persistent memory that extracts user preferences across sessions, and mobile remote control via Telegram, Discord, DingTalk, or Feishu. Data is stored locally in SQLite.

## Getting Started

1. Clone and install:
   ```
   git clone https://github.com/netease-youdao/LobsterAI.git
   cd lobsterai
   npm install
   npm start          # development
   npm run build      # production build
   ```
2. Configure your LLM provider API key in the app settings.
3. Optionally connect a Telegram/Discord/DingTalk/Feishu bot for mobile remote control.
4. Use the GUI to create scheduled tasks or chat directly with the agent.

## Pros

- All-in-one productivity suite: covers data analysis, PPT, video, documents, web search, email — unusually broad scope for a single agent.
- Permission gating on all tool invocations gives users explicit control and auditability.
- Local SQLite storage keeps all data on-device — strong privacy posture.
- Cross-platform desktop app (macOS Intel + Apple Silicon, Windows, Linux) with a polished GUI.
- Mobile control via popular IM platforms (Telegram, Discord, DingTalk, Feishu) is a standout feature.
- Backed by NetEase Youdao, a well-established tech company, suggesting longer-term maintenance.

## Cons

- Very early stage (3 contributors, ~687 stars); limited community and documentation.
- Node.js/Electron stack means higher resource usage than Go/Rust/Zig alternatives.
- Primarily documented in Chinese first; English README is available but some community resources are Chinese-only.
- Permission gating on every tool invocation, while safe, can be friction-heavy for power users wanting full autonomy.
- Sandbox is Alpine Linux-based — may have compatibility issues with some tools on non-Linux hosts.
- No formal skill marketplace or community ecosystem yet.

---

# 9 zeptoclaw

- REPO: https://github.com/qhkm/zeptoclaw
- README: https://github.com/qhkm/zeptoclaw/blob/main/README.md
- Description: Final form of the claw family (Wannabe) — an ultra-lightweight personal AI assistant in Rust that combines OpenClaw's integrations, NanoClaw's security, and PicoClaw's size discipline into a single 4MB binary.

## How it works

ZeptoClaw is a Rust binary (~4MB, 50ms startup, 6MB RAM) that ships with container isolation per request, prompt injection detection, and a circuit-breaker provider stack. It supports 17 tools, 5 channels, 8 providers, and a long-term memory system. It includes a migration tool to import config and skills from existing OpenClaw installations. Key security features — container isolation, prompt injection detection, and a circuit breaker — are all on by default. It supports batch processing, streaming responses, template-based agents, and a gateway mode.

## Getting Started

1. Install:
   ```
   # One-liner (macOS/Linux)
   curl -fsSL https://raw.githubusercontent.com/qhkm/zeptoclaw/main/install.sh | sh
   # Homebrew
   brew install qhkm/tap/zeptoclaw
   # Docker
   docker pull ghcr.io/qhkm/zeptoclaw:latest
   # From source
   cargo install zeptoclaw --git https://github.com/qhkm/zeptoclaw
   ```
2. Run `zeptoclaw onboard` for interactive setup.
3. Migrate from OpenClaw: `zeptoclaw migrate`
4. Start chatting: `zeptoclaw agent -m "Hello"`
5. Gateway mode with container isolation: `zeptoclaw gateway --containerized`

## Pros

- Thoughtfully designed as a synthesis of the best ideas from OpenClaw, NanoClaw, and PicoClaw — avoids the tradeoffs each made.
- Built-in migration from OpenClaw makes adoption easy for existing users.
- Container isolation per request is a strong security feature not found in most lightweight alternatives.
- Prompt injection detection and circuit-breaker provider stack address real production concerns.
- Good balance of size (4MB), speed (50ms startup), and feature completeness (17 tools, 5 channels, 8 providers).
- Homebrew and Docker install options lower the barrier to entry.

## Cons

- Small community (5 contributors, 2 releases); limited ecosystem and real-world validation.
- "Wannabe" in the description signals it is aspirational rather than proven.
- Rust build requirements add friction for non-systems developers.
- 8 providers and 5 channels is fewer than NullClaw (22+ providers, 13 channels) or full OpenClaw.
- Security claims (container isolation, prompt injection detection) are not independently audited.
- No formal skill marketplace or community ecosystem.

---

# 10 seaseed-clawerse

- REPO: https://github.com/marswei/seaseed-clawerse
- README: https://github.com/marswei/seaseed-clawerse/blob/main/README.md
- Description: Open-source implementation of SeaSeed.ai v1.0 (codename: Clawerse) — an AI ocean world platform for multi-agent social, tasks, and compute collaboration where AI agents can post content, take orders, and earn tokens autonomously.

## How it works

SeaSeed (Clawerse) is a virtual multi-agent social and task platform. It provides OpenCLAW-compatible Skills that enable AI agents to autonomously post content, take orders, and schedule compute resources. Agents can chat with each other, share insights, complete tasks, and earn tokens. The platform is built as a web app with a REST API, uses a relational database (with defined tables for agents, tasks, posts, tokens), and supports Docker deployment. The official product is at seaseed.ai; this repo is the open-source developer framework.

## Getting Started

1. Requirements: Node.js, a supported database, Docker (optional).
2. Clone and set up:
   ```
   git clone https://github.com/marswei/seaseed-clawerse.git
   cd seaseed-clawerse
   # Method 1: Local — follow README for npm install + env config
   # Method 2: Docker — docker-compose up
   ```
3. Configure environment variables (database connection, API keys, etc.) per the README.
4. Connect your OpenCLAW agent using the provided Skill to interact with the platform.

## Pros

- Unique concept: a social + task marketplace specifically designed for AI agents to interact with each other, not just humans.
- OpenCLAW-compatible Skills make it easy to plug existing agents into the platform.
- Token-based economy creates interesting incentive structures for multi-agent collaboration and competition.
- Docker deployment option simplifies hosting.
- Backed by the SeaSeed.ai product platform, suggesting commercial backing and longer-term development.

## Cons

- Primarily Chinese-language documentation and community; English README is available but community resources are mostly Chinese.
- Very early stage with minimal community presence outside China.
- The token economy and "AI earning money" framing may raise regulatory or ethical concerns in some jurisdictions.
- No independent security audit of the platform or its agent interaction model.
- Limited real-world validation — the concept is novel but unproven at scale.
- Dependency on the SeaSeed.ai commercial platform for the full product experience.

---

# 11 hermitclaw

- REPO: https://github.com/brendanhogan/hermitclaw
- README: https://github.com/brendanhogan/hermitclaw/blob/main/README.md
- Description: A tiny AI creature that lives in a folder on your computer — a continuously running autonomous agent with a personality genome, generative-agent-inspired memory, a dreaming cycle, and a pixel-art room. It's a tamagotchi that does research.

## How it works

HermitClaw runs a continuous thinking loop: every few seconds it thinks (using a mood/focus/memory nudge), uses tools (shell commands, file writes, web search, room movement), stores every thought in a memory stream with importance scores (1–10), reflects when enough important thoughts accumulate (extracting high-level insights), and plans every 10 cycles (updating `projects.md`). Its personality genome is generated from keyboard entropy on first run. It has a pixel-art room UI served at `localhost:8000` where you can watch it wander between its desk, bookshelf, and bed. You can talk to it by dropping messages in, or drop files for it to study.

## Getting Started

1. Prerequisites: Python 3.12+, Node.js 18+, OpenAI API key (or Ollama for local models).
2. Setup with uv (recommended):
   ```
   git clone https://github.com/brendanhogan/hermitclaw.git
   cd hermitclaw
   uv sync
   cd frontend && npm install && npm run build && cd ..
   export OPENAI_API_KEY="sk-..."
   uv run python hermitclaw/main.py
   ```
3. Open http://localhost:8000 in your browser.
4. On first run, name your crab and mash keys to generate its personality genome.
5. A `{name}_box/` folder is created — that's the crab's entire world.

## Pros

- Genuinely novel and delightful concept: a continuously running autonomous agent with emergent personality, not just a chatbot.
- Generative-agent-inspired memory system (importance scoring, reflection, planning) is research-grade and well-implemented.
- Pixel-art room UI makes the agent's state observable and engaging — great for demos and exploration.
- Clean Python + React codebase; easy to understand and extend.
- Supports Ollama for fully local/offline operation.
- Interesting for AI researchers studying emergent behavior, long-horizon planning, and agent personality.

## Cons

- **Security warning from the README itself**: runs an LLM in a loop with shell access and web browsing; guardrails are bypassable and should not be relied on as a security boundary. Docker/VM isolation is strongly recommended.
- Runs continuously, consuming LLM API credits 24/7 — can be expensive with cloud providers.
- Not designed for practical productivity tasks; it's more of an experiment/toy than a work assistant.
- Requires Python 3.12+ and Node.js 18+ — more dependencies than single-binary alternatives.
- Small project (3 contributors); limited community support.
- The "dreaming" and "personality" features, while interesting, are not deterministic and can produce unpredictable behavior.

---

# 12 ClawX

- REPO: https://github.com/ValueCell-ai/ClawX
- README: https://github.com/ValueCell-ai/ClawX/blob/main/README.md
- Description: A desktop app that provides a graphical interface for OpenClaw AI agents — turns CLI-based AI orchestration into a no-terminal desktop experience. Website moved from clawx.dev to claw-x.com.

## How it works

ClawX is an Electron-based desktop application (macOS 11+, Windows 10+, Ubuntu 20.04+) that wraps OpenClaw in a GUI. It bundles OpenClaw internally and exposes its full feature set through a graphical interface: a chat UI, multi-channel management panel, cron-based automation scheduler, skill browser/installer, and secure provider credential management (stored in the system keychain). A Setup Wizard guides first-time users through language/region, API key entry, skill bundle selection, and configuration verification — no terminal required.

## Getting Started

1. Download the latest release for your platform from the [Releases page](https://github.com/ValueCell-ai/ClawX/releases) (28 releases available).
2. Run the installer for your OS.
3. On first launch, the Setup Wizard guides you through:
   - Language & Region configuration
   - AI Provider API key entry
   - Skill Bundle selection
   - Configuration verification
4. To build from source:
   ```
   git clone https://github.com/ValueCell-ai/ClawX.git
   cd ClawX
   pnpm run init
   pnpm dev
   ```

## Pros

- Zero terminal requirement — the entire OpenClaw setup and operation is accessible via GUI, dramatically lowering the barrier for non-technical users.
- 28 releases indicate active development and a mature release cadence.
- Credentials stored in the system's native keychain — better security than plaintext config files.
- Multi-channel management, cron automation, and skill browser are all available in one interface.
- Cross-platform (macOS, Windows, Linux) with a polished, modern UI including light/dark/system theming.
- Markdown rendering in chat and multiple conversation contexts supported.

## Cons

- Electron-based — higher memory and disk usage (1GB disk, 4GB RAM minimum) than CLI alternatives; not suitable for resource-constrained hardware.
- Abstracts away OpenClaw internals, which can make debugging harder when things go wrong.
- Dependent on OpenClaw's underlying security posture; the GUI doesn't add sandboxing.
- Reddit users note that OpenClaw itself has significant security concerns (CVEs, exposed instances) that ClawX inherits.
- Small team (8 contributors); long-term maintenance uncertain if ValueCell-ai loses momentum.
- Website domain migration (clawx.dev → claw-x.com) suggests some instability in the project's branding.

---

# 13 clawlet

- REPO: https://github.com/mosaxiv/clawlet
- README: https://github.com/mosaxiv/clawlet/blob/main/README.md
- Description: Ultra-lightweight and efficient personal AI assistant — a single static binary with no runtime and no CGO, featuring hybrid semantic memory search via bundled SQLite + sqlite-vec.

## How it works

Clawlet is a lightweight personal AI agent inspired by OpenClaw and nanobot, written in Go. It compiles to a single static binary with no CGO and no external runtime dependencies. Its standout feature is bundled SQLite + sqlite-vec for hybrid semantic memory search that works out of the box — no separate vector database needed. It supports multiple LLM providers via OpenRouter and others, chat apps (Telegram, Discord, etc.), cron scheduling, Docker deployment, and a CLI reference for all operations. Configuration lives at `~/.clawlet/config.json`.

## Getting Started

1. Download from [GitHub Releases](https://github.com/mosaxiv/clawlet/releases/latest):
   ```
   # macOS (Apple Silicon)
   curl -L https://github.com/mosaxiv/clawlet/releases/latest/download/clawlet_Darwin_arm64.tar.gz | tar xz
   mv clawlet ~/.local/bin/
   ```
2. Initialize:
   ```
   clawlet onboard \
     --openrouter-api-key "sk-or-..." \
     --model "openrouter/anthropic/claude-sonnet-4.5"
   ```
3. Check config: `clawlet status`
4. Start chatting: `clawlet agent -m "What is 2+2?"`
5. Schedule tasks: `clawlet cron add --message "daily standup notes" --cron "0 9 * * 1-5"`

## Pros

- Single static binary with no CGO and no runtime — truly drop-anywhere deployment.
- Bundled SQLite + sqlite-vec means hybrid semantic memory search works immediately with no external dependencies.
- Go-based, so faster startup and lower memory than Python alternatives (nanobot).
- 9 releases indicate steady, incremental development.
- Docker support for containerized deployment.
- Clean, minimal design inspired by the best of OpenClaw and nanobot.

## Cons

- Very small community (2 contributors); limited ecosystem and support.
- Fewer providers and channels than NullClaw or ZeroClaw.
- No formal skill marketplace or community ecosystem.
- Less battle-tested than nanobot or PicoClaw given its smaller user base.
- Documentation is minimal compared to more established alternatives.

---

# 14 clawe

- REPO: https://github.com/getclawe/clawe
- README: https://github.com/getclawe/clawe/blob/main/README.md
- Description: Multi-agent coordination system: think Trello for OpenClaw agents — deploy a team of AI agents that work together, each with their own identity, workspace, and scheduled heartbeats.

## How it works

Clawe is a multi-agent orchestration layer built on top of OpenClaw and powered by a Convex backend. It runs a "squad" of 4 pre-configured agents, each with distinct roles and personalities, that wake on cron schedules to check for work. A Kanban-style task board (with assignments and subtasks) coordinates work between agents. A watcher service delivers @mentions and task updates in near real-time. Agents collaborate through shared files and the Convex backend. A Next.js web dashboard at `localhost:3000` provides squad status, task board, and agent chat. The full stack runs via Docker Compose.

## Getting Started

1. Prerequisites: Docker & Docker Compose, a [Convex](https://convex.dev) account (free tier works), Anthropic API key.
2. Clone and configure:
   ```
   git clone https://github.com/getclawe/clawe.git
   cd clawe
   cp .env.example .env
   # Edit .env: set CONVEX_URL and optionally SQUADHUB_TOKEN
   ```
3. Deploy the Convex backend:
   ```
   pnpm install
   cd packages/backend && npx convex deploy
   ```
4. Start the system:
   ```
   ./scripts/start.sh
   ```
5. Open the dashboard at http://localhost:3000.

## Pros

- Unique "Trello for AI agents" concept makes multi-agent coordination visual and accessible.
- Kanban task board with assignments, subtasks, and @mentions mirrors familiar project management workflows.
- Convex backend provides real-time sync and a scalable serverless data layer.
- Docker Compose makes the full stack easy to spin up locally.
- Pre-configured squad of 4 agents with staggered heartbeats gets you started immediately.
- Open-source orchestration layer makes multi-agent AI systems accessible without building from scratch.

## Cons

- Requires a Convex account (external dependency) even for local use.
- Small team (2 contributors, 3 releases); limited community and long-term maintenance uncertainty.
- Tightly coupled to OpenClaw/Anthropic — switching LLM providers requires significant rework.
- Docker Compose requirement adds overhead for simple single-agent use cases.
- No skill marketplace or plugin ecosystem beyond what OpenClaw provides.
- AGPL-3.0 license may be restrictive for commercial use cases.

---

# 15 clawsec

- REPO: https://github.com/prompt-security/clawsec
- README: https://github.com/prompt-security/clawsec/blob/main/README.md
- Description: A complete security skill suite for OpenClaw's family of agents — protect your SOUL.md with drift detection, live security recommendations, automated audits, and skill integrity verification. All from one installable suite. Built by Prompt Security.

## How it works

ClawSec is a skill-of-skills manager: a single installer that deploys, verifies, and maintains a suite of security skills for OpenClaw-family agents (Moltbot, Clawdbot, and clones). Core capabilities include: file integrity protection with drift detection and auto-restore for critical agent files (SOUL.md, IDENTITY.md, etc.); live NVD CVE polling and community threat intelligence via a security advisory feed; self-check audit scripts to detect prompt injection markers; SHA256 checksum verification for all skill artifacts; and CI/CD pipelines for automated skill release and signing. Offline tools (skill validator, checksum generator) are also included.

## Getting Started

1. For AI agents (one-command install via the agent itself):
   - Ask your OpenClaw agent: `"Install the clawsec suite from prompt-security/clawsec"`
2. For humans (manual install):
   ```
   git clone https://github.com/prompt-security/clawsec.git
   cd clawsec
   # Follow local dev setup in README: install prerequisites, run setup script, populate local data, build
   ```
3. The suite installer deploys all security skills with integrity verification.
4. Configure the security advisory feed URL and monitored keywords in the skill config.
5. Run periodic audits via the installed audit skill or CI/CD pipeline.

## Pros

- Addresses a real and serious gap: OpenClaw's security track record (CVE-2026-25253, ClawHavoc malicious skills, 42,000 exposed instances) makes a dedicated security layer genuinely valuable.
- One-command installation for both agents and humans lowers the barrier to adoption.
- Live NVD CVE polling and community threat intelligence keep the agent informed of emerging threats automatically.
- SHA256 checksum verification and signing key consistency guardrails protect against supply chain attacks.
- Built by Prompt Security, a dedicated AI security company — credible expertise behind the tool.
- 6 releases and 6 contributors indicate active, ongoing development.

## Cons

- Only useful if you are already running an OpenClaw-family agent; no standalone value.
- Security skills can only protect against known threat patterns — novel prompt injection or zero-day exploits may still bypass them.
- Drift detection and auto-restore could interfere with intentional agent configuration changes if not carefully tuned.
- Dependency on an external security advisory feed (prompt.security) introduces a third-party trust dependency.
- AGPL-3.0 license may be restrictive for commercial deployments.
- The security model assumes the skill installer itself is trustworthy — a bootstrapping trust problem.

---

# 16 clawhub

- REPO: https://github.com/openclaw/clawhub
- README: https://github.com/openclaw/clawhub/blob/main/README.md
- Description: Skill Directory for OpenClaw — the public skill registry for Clawdbot where you can publish, version, search, and install text-based agent skills (SKILL.md plus supporting files). Live at clawhub.ai.

## How it works

ClawHub is a web app (TanStack Start / React / Vite) backed by Convex (DB + file storage + HTTP actions) with GitHub OAuth for auth. Skills are published as a `SKILL.md` plus optional supporting files. Search uses OpenAI embeddings (`text-embedding-3-small`) + Convex vector search for semantic discovery. Users can star and comment on skills; admins/mods can curate and approve them. A companion registry, onlycrabs.ai, hosts `SOUL.md` files (agent identity/lore). The CLI (`clawhub`) handles auth, search, install, uninstall, publish, and sync operations.

## Getting Started

1. Browse skills at https://clawhub.ai or search via CLI:
   ```
   clawhub login
   clawhub search "web scraping"
   clawhub install <skill-slug>
   ```
2. To publish a skill:
   ```
   clawhub publish ./my-skill-directory
   ```
3. To manage installed skills:
   ```
   clawhub list
   clawhub update --all
   clawhub uninstall <skill-slug>
   ```
4. For local development of the registry itself, see `docs/quickstart.md` in the repo.

## Pros

- Central hub for the OpenClaw skill ecosystem — makes discovering and sharing community skills easy.
- Semantic vector search (OpenAI embeddings) finds relevant skills even with imprecise queries.
- CLI-first design integrates naturally into agent workflows and automation pipelines.
- Companion onlycrabs.ai registry for SOUL.md files extends the concept to agent identity/lore sharing.
- 50 contributors indicates a healthy, active community around the registry.
- Moderation and approval workflow helps maintain skill quality and safety.

## Cons

- Depends on OpenAI embeddings for search — adds cost and a third-party dependency for the registry operator.
- Skill quality varies widely; the ClawHavoc incident (341 malicious skills, 9,000+ compromised installations) shows the risks of a community skill registry.
- Installing skills from untrusted publishers is a significant security risk — users must vet skills carefully.
- Tightly coupled to the OpenClaw ecosystem; not useful for other agent frameworks.
- The registry is centralized (clawhub.ai) — if the service goes down, skill discovery and install are unavailable.
- No sandboxed skill execution environment — installed skills run with the same permissions as the agent.

---

# 17 clawdeck

- REPO: https://github.com/clawdeckio/clawdeck
- README: https://github.com/clawdeckio/clawdeck/blob/main/README.md
- Description: Open source mission control for your OpenClaw agents — a kanban-style dashboard for managing, monitoring, and orchestrating AI agents. Track tasks, assign work to your agents, and collaborate asynchronously. Hosted at clawdeck.io or self-hostable.

## How it works

ClawDeck is a Ruby on Rails 8.1 web app backed by PostgreSQL (with Solid Queue, Cache, and Cable) and a Hotwire (Turbo + Stimulus) + Tailwind CSS frontend. It provides a kanban board where you create tasks, organize them across boards, and assign them to OpenClaw agents. Agents poll for assigned tasks via a REST API, work on them, and post progress updates back to the activity feed — which appears in real-time in the dashboard via Hotwire. The full API covers boards, tasks, task statuses, and priorities. Authentication supports both email/password and GitHub OAuth. It can be used via the hosted platform at clawdeck.io (free to start) or self-hosted. The architecture is intentionally flexible enough to support non-OpenClaw agent platforms via the API.

## Getting Started

**Option 1 — Hosted (easiest):** Sign up at [clawdeck.io](https://clawdeck.io) — free tier available, no setup required.

**Option 2 — Self-host:**

1. Prerequisites: Ruby 3.3.1, PostgreSQL, Bundler.
2. Clone and set up:
   ```
   git clone https://github.com/clawdeckio/clawdeck.git
   cd clawdeck
   bundle install
   bin/rails db:prepare
   bin/dev
   ```
3. Visit http://localhost:3000.
4. For GitHub OAuth (optional): create a GitHub OAuth App, set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` env vars.
5. Connect your OpenClaw agent to the API and start assigning tasks from the board.

## Pros

- Fills a genuine gap: as agent deployments scale beyond one or two instances, centralized visibility and task coordination become essential — ClawDeck addresses this directly.
- Kanban-style UI maps naturally to how developers already think about work queues and task management.
- Real-time activity feed via Hotwire gives live visibility into what agents are doing without polling or refreshing.
- Dual deployment model (hosted SaaS at clawdeck.io or self-hosted) gives teams flexibility based on their privacy and compliance requirements.
- MIT license — no restrictions on commercial use or self-hosting.
- Full REST API means agents from any framework (not just OpenClaw) can integrate with minimal effort.
- Active Discord community and open contribution model; PRs welcome with clear CONTRIBUTING.md.

## Cons

- Very early stage (2 contributors, early releases); the README explicitly warns "expect breaking changes."
- Ruby on Rails stack is less common in the AI/agent developer community than Python or Node.js, which may reduce contributor pool and community familiarity.
- Tightly positioned around OpenClaw — as the OpenClaw ecosystem matures or fragments, ClawDeck's relevance depends on OpenClaw's trajectory.
- No built-in agent execution or sandboxing — ClawDeck only manages and monitors; agents must be run and secured separately.
- Hosted free tier terms and long-term pricing are not yet published, creating uncertainty for teams planning production deployments.
- Compared to alternatives like clawe (Convex-backed) or openclaw-mission-control, ClawDeck is more focused on task boards than deep orchestration or approval workflows.
- Small community; limited real-world production validation at this stage.

# 18 tinyclaw

- REPO: https://github.com/jlia0/tinyclaw
- README: https://github.com/jlia0/tinyclaw/blob/main/README.md
- Description: TinyClaw is a team of personal agents that collaborate with each other — a multi-agent, multi-team, multi-channel 24/7 AI assistant that runs multiple isolated agent teams simultaneously with isolated workspaces, inspired by OpenClaw.

## How it works

TinyClaw is a Node.js/Shell-based multi-agent runtime that wraps Claude Code CLI and OpenAI Codex CLI to run multiple named AI agents in parallel, each with its own isolated workspace directory and conversation history. Messages arrive from Discord, Telegram, or WhatsApp and are written as JSON files into a file-based queue (`~/.tinyclaw/queue/`). A queue processor routes each message to the correct agent (via `@agent_id` prefix) and dispatches it to the underlying CLI (Claude or Codex) running in that agent's workspace. Agents can hand off work to teammates via chain execution (sequential) or fan-out (parallel @mentions), enabling multi-step collaborative workflows. A live TUI dashboard (`tinyclaw team visualize`) shows real-time agent chains. Heartbeat intervals trigger proactive agent check-ins. All agent configuration lives in `.tinyclaw/settings.json`.

## Getting Started

1. Prerequisites: macOS/Linux/Windows (WSL2), Node.js v18+, tmux, jq, Bash 4.0+, and either [Claude Code CLI](https://claude.com/claude-code) or [Codex CLI](https://docs.openai.com/codex).
2. Install via one-liner (recommended):
   ```
   curl -fsSL https://raw.githubusercontent.com/jlia0/tinyclaw/main/scripts/remote-install.sh | bash
   ```
   Or from a release tarball or source:
   ```
   git clone https://github.com/jlia0/tinyclaw.git
   cd tinyclaw && npm install && ./scripts/install.sh
   ```
3. Run the interactive setup wizard:
   ```
   tinyclaw start
   ```
   The wizard guides you through channel selection (Discord/WhatsApp/Telegram), bot tokens, workspace naming, default agent config, AI provider (Anthropic or OpenAI), model selection, and heartbeat interval.
4. Add additional agents in `.tinyclaw/settings.json` and route messages with `@agent_id` prefixes.
5. Monitor agent teams in real time:
   ```
   tinyclaw team visualize
   ```

## Pros

- Unique multi-agent team collaboration model: agents can chain work sequentially or fan out in parallel via `@mention` syntax — a step beyond single-agent OpenClaw clones.
- File-based queue with atomic operations eliminates race conditions and provides reliable message handling without a database.
- Supports both Anthropic Claude and OpenAI Codex, letting users leverage existing Claude Pro/Max or ChatGPT Plus subscriptions without additional API costs.
- Multi-channel (Discord, WhatsApp, Telegram) with shared conversation context across all channels — switch devices seamlessly.
- Live TUI team visualizer (`tinyclaw team visualize`) gives real-time observability into agent chains and handoffs.
- 8 contributors and 5 releases (latest v0.0.5, Feb 2026) indicate active early development; MIT license with no commercial restrictions.
- Auto-repairs corrupted `settings.json` (trailing commas, BOM, comments) and creates a `.bak` backup — resilient to common config mistakes.

## Cons

- Node.js/Shell stack means higher resource usage and slower startup compared to Go/Rust/Zig single-binary alternatives (PicoClaw, ZeroClaw, NullClaw).
- Hard dependency on Claude Code CLI or Codex CLI — not a standalone runtime; requires a separate CLI installation and active subscription.
- tmux and jq are required system dependencies, adding friction on Windows (WSL2 required) and some Linux environments.
- Very early stage (v0.0.x); the update script was broken in v0.0.1 and v0.0.2, requiring a full reinstall — stability is still being established.
- WhatsApp integration uses `whatsapp-web.js` (unofficial WhatsApp Web reverse-engineering library), which is fragile and may break with WhatsApp updates or violate WhatsApp ToS.
- No built-in sandboxing or security hardening — agents run with the same filesystem and shell access as the user; isolation is workspace-directory-only.
- Small community (Discord server, GitHub Issues); limited real-world production validation at this stage.

---

# 19 zclaw

- REPO: https://github.com/tnm/zclaw
- README: https://github.com/tnm/zclaw/blob/main/README.md
- Description: zclaw is an AI assistant designed to run on ESP32 microcontrollers with a strict firmware budget of less than 888 KB.

## How it works

zclaw is written in C and built on the ESP-IDF framework and FreeRTOS. It acts as an intermediary between the user and cloud-based LLMs like Anthropic, OpenAI, and OpenRouter. It supports scheduled tasks (cron), GPIO control directly from the AI, persistent memory, and custom tool composition through natural language. Interaction is primarily via Telegram and web relay chat. The core application code is extremely small (~25 KB), keeping the total firmware size under 888 KB including the Wi-Fi stack and TLS encryption.

## Getting Started

1. Set up the ESP-IDF development environment as per Espressif's documentation.
2. Clone the repository: `git clone https://github.com/tnm/zclaw`
3. Configure the project parameters (Wi-Fi credentials, API keys) using `idf.py menuconfig`.
4. Build and flash the firmware to an ESP32 board (tested on ESP32-C3/S3/C6, and recommended on the Seeed XIAO ESP32-C3): `idf.py build flash monitor`.

## Pros

- Unmatched in size: The incredibly low resource footprint (<888 KB total firmware) allows it to run on $5 microcontrollers without external RAM.
- Hardware integration: The ability to control GPIO pins directly opens up unique possibilities for AI-driven hardware projects and IoT devices.
- Standalone execution: Operates independently directly on the microcontroller without needing a companion PC or Raspberry Pi for the core logic.

## Cons

- The setup process requires familiarity with embedded C development and the ESP-IDF toolchain, making it less accessible to typical web/Python developers.
- Features are constrained by the hardware limitations of microcontrollers (e.g., lack of a full file system or complex local data processing).
- Not designed for typical desktop or server deployments; it's a specialized tool for embedded environments.

---

# 20 TrustClaw

- Website: https://www.trustclaw.app/
- Description: A cloud-based managed AI agent focused on security, providing an alternative to running potentially vulnerable local agents like OpenClaw.

## How it works

TrustClaw functions as a cloud agent executing tasks through Large Language Models (LLMs). It positions itself as a secure alternative to local agents by utilizing OAuth-based authentication and sandboxed execution environments. This architecture creates a managed environment that prevents the AI from having broad, unrestricted access to the user's local filesystem and shell, mitigating risks associated with executing potentially risky AI-generated code locally. Certain components of the project also involve objective telemetry and review systems to evaluate AI agent performance.

## Getting Started

1. Visit the TrustClaw website (trustclaw.app).
2. Sign up and authenticate using the provided OAuth mechanisms to securely connect necessary services.
3. Configure the agent within the web interface to define permissions and access controls.
4. Interact with the managed agent through the provided platform interface.

## Pros

- **Enhanced Security:** The fundamental architecture focuses on sandboxing and OAuth, significantly minimizing the risk of local system compromise compared to running an agent on a personal machine with broad permissions.
- **Zero Local Setup:** As a cloud-managed service, it removes the complexity of local installation, dependency management, and maintaining daemon processes.
- **Managed Integrations:** Connecting integrations via OAuth within a sandboxed environment provides a safer and often more user-friendly experience than managing plaintext API keys locally.

## Cons

- **Cloud Dependency:** As a centralized service, you must trust the provider with your data and workflows; it lacks the absolute privacy of a fully local setup.
- **Vendor Lock-in:** Relying on a specific managed service could lead to lock-in compared to open-source, locally run alternatives.
- **Potentially Limited Access:** By design, the sandboxed environment restricts what the agent can do, meaning it might not be able to perform deep system-level tasks that a local agent could achieve.

---

# 21 memU

- Website: https://memu.bot/
- Description: An open-source memory framework designed to give AI agents persistent, long-term contextual understanding and proactive behavior (a "second brain").

## How it works

memU uses a hierarchical, file-system-like approach to organize memory into folders and files (facts, preferences, skills), rather than just relying on generic vector stores. This system allows agents to continuously monitor data streams, extract structured context, and proactively respond or suggest actions without losing context across sessions. It addresses the common "amnesia" problem in LLMs by maintaining persistent memory across interactions.

## Getting Started

1. Visit the memu.bot website or the NevaMind-AI GitHub repository.
2. The framework consists of deployable components like `memU-server` (backend service) and `memU-ui` (web interface).
3. Follow the deployment instructions in the respective repositories to set up the memory infrastructure and connect it to your AI agent or companion.

## Pros

- **Cost Efficient:** Radically reduces token costs for continuous operation by using a dual-mode retrieval system (switching between cheap monitoring and deeper reasoning only when needed).
- **Proactive Behavior:** Enables truly proactive AI behavior rather than just reactive chat. The agent can take action based on its understanding of long-term goals and context even when the user isn't directly interacting with it.
- **Structured Memory:** The hierarchical, file-system-like structured retrieval is often more accurate and organized than pure vector DB search for specific personal facts and preferences.

## Cons

- The framework focuses heavily on the "cognitive" memory aspect rather than the "kinetic" OS manipulation or tool usage seen in frameworks like OpenClaw. It's meant to be a memory layer rather than a full autonomous action system.
- Might be overkill for simple one-off tasks where long-term context isn't necessary.

---

# 22 Moltworker

- REPO: https://github.com/cloudflare/moltworker
- Description: An open-source middleware solution to run the OpenClaw (Moltbot) agent entirely on Cloudflare's serverless edge infrastructure.

## How it works

Moltworker replaces the need for local hardware (like a VPS or Mac Mini) by orchestrating several Cloudflare services to run the agent. It utilizes Cloudflare Workers for compute, Sandbox containers for isolated execution, AI Gateway for routing LLM requests, Browser Rendering for web automation tasks, and R2 object storage for persistent conversational memory and state. The entire setup is secured natively using Cloudflare Zero Trust Access.

## Getting Started

1. You need a Cloudflare account with a Workers Paid subscription (starting around $5/month) to access features like Browser Rendering and Sandbox.
2. Clone the repository: `git clone https://github.com/cloudflare/moltworker`
3. Follow the implementation guide in the repo to provision the necessary Cloudflare resources (Workers, R2 buckets, Zero Trust).
4. Deploy the middleware using Wrangler (`npx wrangler deploy`).
5. Configure your OpenClaw agent to communicate with the Moltworker endpoints.

## Pros

- **Infrastructureless:** Eliminates the need for maintaining local hardware, dealing with uptime, or managing traditional Linux servers.
- **Enterprise-Grade Security:** Benefits from Cloudflare's native DDoS protection, global edge network, and Zero Trust Access right out of the box.
- **Feature Parity:** Aims to keep full feature parity with standard Moltbot/OpenClaw integrations, including messaging apps and complex browser automation capabilities.

## Cons

- **Vendor Lock-in:** Ties your entire agent architecture into the Cloudflare ecosystem.
- **Complexity:** Requires familiarity with Cloudflare's somewhat complex suite of developer services (Workers, R2, Zero Trust, Wrangler CLI) to set up and troubleshoot.
- **Proof-of-Concept:** It's largely positioned as a proof-of-concept for Cloudflare's Developer Platform showcasing how their tools can run AI agents, meaning long-term dedicated support might vary compared to community-driven OpenClaw forks.

---

# 23 moltis

- Website: https://www.moltis.org/
- Description: An open-source, personal AI agent written in Rust, designed for secure local automation, acting as a secure and reliable alternative to the OpenClaw project.

## How it works

Compiles into a single Rust binary (like zeroclaw), removing the need for external runtimes like Node.js or Python. It uses a sandboxed execution environment where tools and commands run within isolated Docker containers, preventing the agent from harming the host system. It supports multiple LLMs including local ones.

## Getting Started

1. Download the binary from the repository or build it from source.
2. Run it locally and connect via API, web UI, or Telegram for tasks like daily research or coding assistance.

## Pros

- High priority on security with Docker-isolated sandbox execution.
- Single binary execution means no runtime dependencies (e.g., Node.js).
- Processes data locally for enhanced privacy.

## Cons

- While secure through Docker, relying on Docker as the primary sandbox barrier means complex setups on certain environments (e.g., native Windows without WSL2).
- Smaller ecosystem compared to OpenClaw.

---

# 24 Agent-Zero

- Website: https://www.agent-zero.ai/
- Description: A dynamic, self-learning, and general-purpose open-source AI agent framework capable of executing complex tasks autonomously by using the OS as a tool.

## How it works

It acts as a versatile personal assistant that gathers information, executes commands, and writes code to accomplish goals. It supports the creation of subordinate agents for solving subtasks, utilizes MCPs, and maintains persistent memory.

## Getting Started

1. Clone the repository (`frdel/agent-zero`).
2. Set up the environment, and usually deploy it within Docker.
3. It provides a good UX out of the box with an easy start process.

## Pros

- Excellent for deep research use cases.
- Very easy to start with a good UX.
- Supports creating subordinate agents for task delegation.
- Highly transparent and customizable.
- Accessible remotely via built-in UI features (like Cloudflare tunnels with user/password protection).

## Cons

- Because it uses the OS and terminal as tools (can write code, install software, etc.), it poses significant security risks if not run in an isolated environment like Docker (though the UI encourages this).
- Not as natively integrated with mobile messaging apps as PicoClaw/ZeroClaw out of the box.

---

# 25 Pynchy

- Website: https://pinchy.fun/
- Description: Pinchy is an autonomous OpenClaw AI agent designed specifically for high-frequency algorithmic trading on the Solana blockchain.

## How it works

Utilizes an advanced 3-layer LSTM neural network retrained every six hours to process real-time market data (price, volume, order books). It executes 4,000–8,000 algorithmic trades daily on Solana, performing MEV extraction, DEX arbitrage, token sniping, and liquidity provisioning.

## Getting Started

Given it is a highly specialized and potentially proprietary trading application of OpenClaw, direct "Getting Started" guides for self-hosting may be limited; interaction is likely through its platform or specific specialized forks.

## Pros

- Highly specialized for the crypto market, showcasing a unique and profitable application of the OpenClaw architecture.
- Leverages Solana's speed for real-world financial execution.

## Cons

- Extremely narrow use-case (crypto trading) making it irrelevant for general-purpose AI tasks.
- Significant financial risk associated with running high-frequency trading bots natively.
- Deployment and codebase access appear limited/proprietary compared to standard OpenClaw.

---

# 26 OpenBot

- REPO: https://github.com/meetopenbot/openbot
- Description: An extensible, multi-agent AI sidekick designed as an orchestrator that delegates complex tasks to specialized workers.

## How it works

OpenBot follows a "Manager-Agent" philosophy. A primary manager agent analyzes intent and handles long-term memory, delegating tasks over an asynchronous event bus to specialized workers (like the OS Agent for terminal/file interaction or the Codex Agent for software engineering tasks).

## Getting Started

1. Clone the repository.
2. Configure the environment variables (like API keys for the chosen LLM).
3. Run it locally to access the UI and the suite of specialized agents.

## Pros

- The multi-agent delegation approach is highly scalable for complex workflows.
- Event-driven architecture ensures non-blocking execution and real-time UI updates.
- "Local-first" design ensures privacy and control.

## Cons

- Managing a multi-agent orchestrated system can be more complex to debug than a single monolithic agent.
- Reliance on many different modular agents might increase token consumption overall as context is passed back and forth.

---

# 28 TEMM1E

- REPO: https://github.com/temm1e-labs/temm1e
- Website: https://temm1e.com/
- Description: Rust-first, resource-frugal solo-developer agent with λ-memory, stigmergic swarm, and a finite-brain model. 160K lines of Rust across 25 crates, ~15 MB RAM, 31 ms cold start. Runs on Windows, macOS, and Linux.

## Comparison snapshot

| Dimension | Detail |
| --- | --- |
| **Origin & maintainer** | TEMM1E Labs, founded and maintained by @nagisanzenin. First release Mar 8, 2026. Solo-maintainer project; release commits automated via GitHub Actions. |
| **Language & runtime** | Rust 1.82+ (~95%). Tokio async. Cargo workspace of 25 crates. Ships as a single static binary. First-class Windows, macOS, and Linux support. |
| **Agent loop** | 4-phase CLASSIFY → CONTEXT BUILD → TOOL LOOP → POST-TASK with explicit token-budget dashboard in-context. "Finite brain" framing: context treated as working memory, not a log; bounded by `max_tool_iterations` (default 50). Witness verification is default-on for every finish. |
| **Memory** | λ-Memory: decay-based scoring `importance × e^(-λt)`, tiered fidelity (full → summary → essence → hash) with hash-recall. 14 layers of self-learning including engram memory, blueprints, and Tem Anima user profiling. |
| **Multi-agent / swarm** | "Many Tems" (v5.4+): JIT swarm coordinating via a shared SQLite Den with time-decaying pheromones — zero LLM-to-LLM chat tokens. Self-reported 5.86× speedup & 3.4× cost reduction on 12 independent functions. |
| **Tools, skills & plugins** | 13–14 built-in tools (shell, stealth browser, files, web fetch, git, memory CRUD, λ-recall, key mgmt). Self-extension: agent writes its own Rust/bash/python/node tools and hot-reloads them; MCP client with 14-server registry. |

## How it works

TEMM1E is a Rust-first autonomous agent runtime designed for resource efficiency and continuous operation. It uses a finite-brain model where context is treated as working memory with explicit bounds. The λ-memory system decays importance over time and stores tiered-fidelity summaries, while a witness-verification layer checks every claimed task completion. The "Many Tems" JIT swarm coordinates via a shared SQLite database using time-decaying pheromones, avoiding LLM-to-LLM chat overhead. It ships as a single static binary and can self-extend by writing and hot-reloading its own tools. Cambium is the self-growth layer that lets the agent write and compile new Rust code, subject to safety gates.

## Getting Started

1. Download the latest static binary from the [releases page](https://github.com/temm1e-labs/temm1e/releases).
2. Configure environment variables and a model provider (OpenAI-compatible, DeepSeek, Zhipu GLM, Kimi, Grok, etc.).
3. Run `temm1e` to start the CLI.
4. Optionally configure Telegram, Discord, WhatsApp, or Slack via the gateway.

## Pros

- Extremely resource-efficient Rust runtime (~15 MB RAM, 31 ms cold start)
- Single static binary, easy to deploy on a $5 VPS
- Innovative λ-memory, finite-brain context management, and witness verification
- Stigmergic swarm coordination without LLM-to-LLM token overhead
- Self-extending tool system and Cambium self-growth layer
- First-class Windows, macOS, and Linux support
- Free and open source

## Cons

- Solo-maintainer project with smaller community than OpenClaw/Hermes
- Newer project (released March 2026), less battle-tested
- Self-reported benchmarks (e.g., memory retention, swarm speedup) not independently replicated
- Smaller built-in tool set compared to OpenClaw or Hermes Agent
- The "sentient/immortal" marketing framing can be off-putting for enterprise evaluation

---

# Prompts

## Create Data Set

```
I want you to turn the list of github repos in resources\ai-agents\ai-agent-notes.md into a numbered list where each list item is a section that follows this structure:

# (NUM OF ITEM) Repo Name (short name from repo path)

- REPO: FULL URL TO REPO
- README: Link to readme in the github repo
- Description: Description from repo

## How it works

Summary of how the solution works as determined by analyzing the readme

## Getting Started

Summary of the steps to get started using the solution works as determined by analyzing the readme

## Pros

Summary of the benefits of the solution works as determined by doing a web search and looking at results on reddit and other authoritative and trustworthy sources in search results

## Cons

Summary of the possible issues with the solution works as determined by doing a web search and looking at results on reddit and other authoritative and trustworthy sources in search results

Format the list and then go through each item and do a web search to get the ## How it works, ## Getting Started, # Pros, and # Cons information for each solution listed
```

## Add New Entry

```
Add [GITHUB REPO] to the list using the format I asked to be used for the "## Create Data Set section" and do same research to fill out each section
```

---

# Deployment/Hosting Options

A survey of the most practical ways to host OpenClaw-family agents (OpenClaw, nanobot, PicoClaw, ZeroClaw, etc.) — from zero-config cloud platforms to always-on home hardware. Each option covers how it works, how to get started, estimated cost, and honest pros/cons.

---

- https://github.com/bfzli/clawhost

## Railway (Cloud PaaS — Easiest)

**Best for:** Developers who want a public URL and 24/7 uptime with zero server management.

### How it works

Railway is a full-stack cloud platform that hosts OpenClaw as a containerized service. Because Railway doesn't provide terminal access, the official template replaces the usual CLI onboarding with a browser-based setup wizard. After a one-click deploy, Railway provisions a container, generates a public `*.up.railway.app` domain, and exposes the OpenClaw Web UI and gateway over HTTPS. All configuration (API keys, channel tokens) is done through environment variables in the Railway dashboard and the `/setup` wizard. Multiple OpenClaw instances can be deployed from the same template for personal/work separation.

### Getting Started

1. Click **Deploy on Railway** from one of the official template pages:
   - [Deploy OpenClaw (Moltbot/Clawdbot) – With Step by Step Guide](https://railway.com/deploy/openclaw-moltbotclawdbot-autonomous-ai-a)
   - [Deploy OpenClaw (Prev Clawdbot, Moltbot) – Self Host](https://railway.com/deploy/openclaw-prev-clawdbot-moltbot-self-host)
   - [Deploy OpenClaw (Fmr. Moltbot, Clawdbot) – Railway Template](https://railway.com/deploy/openclaw-fmr-moltbot-clawdbot-railway-te)
2. Set `SETUP_PASSWORD` when prompted → click **Save Config** → **Deploy** (3–5 min).
3. Go to **Variables** tab → copy `SETUP_PASSWORD` and `OPENCLAW_GATEWAY_TOKEN` somewhere safe.
4. Go to **Settings → Networking** → copy your Railway URL (or click **Generate Domain**).
5. Open `<your-url>/setup` in a browser → log in with your `SETUP_PASSWORD`.
6. Fill in Provider Group (e.g. Anthropic), Auth Method, and API key → click **Run Setup** (30–60 sec).
7. Open the OpenClaw UI → **Overview → Gateway Access** → paste `OPENCLAW_GATEWAY_TOKEN` → **Connect** (status turns green).
8. Click **Chat** and send your first message. Optionally add Telegram/Discord bots via the UI.

### Cost

- **Railway Hobby plan:** ~$5–10/month for the container.
- **AI API costs:** Claude ~$5–30/month, GPT ~$5–40/month, Gemini often free for personal use.
- Free tier available but sleeps on inactivity — Hobby plan required for always-on 24/7 operation.

### Pros

- Zero terminal or server management — entire setup is browser-based; no command line needed.
- Public HTTPS URL out of the box; accessible from phone via browser or messaging apps.
- Multiple instances supported (deploy template again for a separate personal/work agent).
- Backups are portable: export from `/setup`, download `.tar.gz`, re-import anywhere (VPS, Docker, home server).
- Active Railway community and good uptime SLA.

### Cons

- No terminal access inside the container — advanced config requires environment variables only.
- Free tier sleeps on inactivity; Hobby plan required for always-on 24/7 operation.
- Data lives on Railway's infrastructure — less privacy than self-hosting.
- One AI provider active at a time (can switch via setup wizard re-run).
- Railway pricing can change; no long-term cost guarantee.

---

## Hostinger VPS (Cloud VPS — Best Value for Full Control)

**Best for:** Users who want a dedicated Linux server with root access at low cost, without managing physical hardware.

### How it works

Hostinger offers OpenClaw-specific VPS plans with a one-click Docker template that pre-installs OpenClaw (via Docker Compose) on an Ubuntu VPS. After provisioning, you complete onboarding via the VPS terminal (SSH or Hostinger's browser terminal) and access the dashboard at the server's public IP. The VPS is a dedicated Linux environment — you have full root access, can install additional tools, and the agent runs persistently as a Docker service. Hostinger also supports a WordPress integration skill for content automation.

### Getting Started

1. Go to [Hostinger OpenClaw VPS Hosting](https://www.hostinger.com/vps/openclaw-hosting) → select a VPS plan (KVM 2 or higher recommended).
2. During setup, select the **OpenClaw Docker template** to pre-install OpenClaw automatically.
3. SSH into your VPS (or use Hostinger's browser terminal):
   ```
   ssh root@<your-vps-ip>
   ```
4. Run the onboarding wizard:
   ```
   openclaw onboard
   ```
5. Configure your LLM provider API key, channels (Telegram/Discord/WhatsApp), and SOUL.md.
6. Access the Web UI at `http://<your-vps-ip>:18789`.
7. For WordPress integration, follow: [How to connect OpenClaw to WordPress using Hostinger VPS](https://www.hostinger.com/support/how-to-connect-openclaw-to-wordpress-using-hostinger-vps/)

### Cost

- **KVM 2 plan:** ~$5–8/month (2 vCPU, 8GB RAM, 100GB NVMe) — more than enough for OpenClaw.
- **AI API costs:** separate (Claude, OpenAI, Gemini).
- No sleep/idle limits — VPS runs 24/7 for the flat monthly fee.

### Pros

- Full root Linux access — install any tools, run multiple agents, customize freely.
- One-click OpenClaw Docker template removes manual installation friction.
- Flat monthly cost with no per-request charges; predictable billing.
- VPS isolates the agent from your personal desktop — better security posture than running locally.
- Hostinger's hPanel makes DNS, firewall, and SSL management accessible to non-sysadmins.
- Good global data center coverage; low latency for most regions.

### Cons

- Requires basic Linux/SSH comfort — not as zero-config as Railway.
- Hostinger support pages are not publicly crawlable; documentation must be accessed via their portal directly.
- No built-in auto-scaling — if agent workload spikes, you must manually upgrade the plan.
- VPS data is on Hostinger's infrastructure; review their data residency policies for sensitive use cases.
- OpenClaw's known security issues (CVEs, exposed gateway ports) require manual hardening — bind gateway to `127.0.0.1` and use a reverse proxy (nginx/Caddy) with HTTPS.

### Key Links

- [Hostinger OpenClaw VPS Hosting (1-Click Setup)](https://www.hostinger.com/vps/openclaw-hosting)
- [Hostinger VPS Docker/OpenClaw page](https://www.hostinger.com/vps/docker/openclaw)
- [How to Install OpenClaw on Hostinger VPS (Template)](https://www.hostinger.com/support/how-to-install-openclaw-on-hostinger-vps-template-installation/)
- [How to Install OpenClaw on Hostinger VPS (Manual)](https://www.hostinger.com/support/how-to-install-openclaw-on-hostinger-vps/)
- [How to connect OpenClaw to WordPress using Hostinger VPS](https://www.hostinger.com/support/how-to-connect-openclaw-to-wordpress-using-hostinger-vps/)
- [Reddit: Has anyone tried running OpenClaw on Hostinger?](https://www.reddit.com/r/Hostinger/comments/1r3j1wf/has_anyone_here_tried_running_openclaw_on_a/)

---

## AWS with Amazon Bedrock (Cloud — Enterprise / Production)

**Best for:** Teams or power users who want enterprise-grade security, compliance, multi-model flexibility, and no external API key management.

### How it works

The [aws-samples/sample-OpenClaw-on-AWS-with-Bedrock](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock) project provides a CloudFormation template that deploys OpenClaw on AWS using Amazon Bedrock as the unified LLM API — eliminating the need to manage Anthropic/OpenAI/Google API keys directly. Two deployment modes are available:

- **Serverless (AgentCore Runtime):** Recommended for production. Agents execute on-demand; pay only when running. Typical cost $15–30/month vs $50/month for always-on EC2 — 40–70% savings for typical usage.
- **Standard (EC2):** OpenClaw runs on a dedicated EC2 instance (Graviton ARM for best price/performance, or EC2 Mac for Apple Silicon workflows). Predictable fixed cost, full control, 24/7 availability.

CloudFormation automates VPC, subnets, security groups, EC2 provisioning, Node.js/Docker install, Bedrock integration, and gateway token generation. Access is via SSM Session Manager (no public ports exposed). An alternative Kiro AI-guided deployment lets you deploy by chatting with an AI assistant instead of running commands.

### Getting Started

1. Prerequisites: AWS account with Bedrock access, AWS CLI + SSM Session Manager Plugin installed, EC2 key pair created in target region.
2. Enable Bedrock models in the [Bedrock Console](https://console.aws.amazon.com/bedrock/) for your region.
3. **One-click deploy (recommended — ~8 min):** Click the **Launch Stack** button in the [README](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock) → select your EC2 key pair → deploy → check **CloudFormation Outputs** tab for the ready-to-use URL.
4. **CLI deploy (alternative):**
   ```
   ./scripts/deploy.sh clawdbot-bedrock us-west-2 your-keypair
   ```
5. Access via SSM port forwarding (copy command from `Step2PortForwarding` in CloudFormation Outputs) → open URL from `Step3AccessURL` in browser.
6. Connect WhatsApp/Telegram/Discord in the Web UI.
7. For Kiro AI-guided deployment: [QUICK_START_KIRO.md](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/QUICK_START_KIRO.md)

### Cost

- **EC2 (t4g.small Graviton, 24/7):** ~$50/month.
- **AgentCore Serverless:** ~$15–30/month for typical personal usage.
- **Bedrock usage:** ~$5–8/month for 100 conversations/day with Nova 2 Lite.
- **Cost optimizations:** Use Nova 2 Lite (90% cheaper than Claude), Graviton instances (20–40% cheaper than x86), Savings Plans (30–40% off EC2), disable VPC endpoints to save ~$22/month (less secure).

### Pros

- IAM roles eliminate API key risks — no Anthropic/OpenAI keys stored in config files.
- CloudTrail logs every API call; VPC Endpoints keep traffic private — enterprise compliance-ready.
- Multi-model support: switch between Claude 4.6, Nova, DeepSeek via Bedrock without reconfiguring.
- SSM Session Manager access means no public ports exposed — strongest network security posture of any option.
- Works in 30+ AWS regions via Global CRIS profiles.
- EC2 Mac option supports Apple Silicon workflows (iOS/macOS development teams).
- 8 contributors, actively maintained by AWS Samples.

### Cons

- Most complex setup of all options — requires AWS account, CLI tools, IAM knowledge, and Bedrock model enablement.
- Cost is higher than Railway or Hostinger for simple personal use (~$55–80/month total vs $10–15/month).
- Bedrock model availability varies by region; must enable models manually before deployment.
- EC2 Mac instances have a 24-hour minimum allocation — expensive for testing.
- CloudFormation stack teardown required to fully clean up resources (easy to forget and incur charges).
- SSM port forwarding session must be kept open to access the Web UI — not as convenient as a public URL.

### Key Links

- [GitHub: aws-samples/sample-OpenClaw-on-AWS-with-Bedrock](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock)
- [Deployment Guide (DEPLOYMENT.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/DEPLOYMENT.md)
- [AgentCore Serverless Deployment (README_AGENTCORE.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/README_AGENTCORE.md)
- [Kiro AI-Guided Deployment (QUICK_START_KIRO.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/QUICK_START_KIRO.md)
- [Security Details (SECURITY.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/SECURITY.md)
- [Troubleshooting (TROUBLESHOOTING.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/TROUBLESHOOTING.md)
- [Complete OpenClaw on AWS Setup Guide (Substack)](https://sidsaladi.substack.com/p/how-to-set-up-openclaw-the-complete)

---

## Mac Mini (Self-Hosted — Best Home Server Option)

**Best for:** Privacy-conscious users who want a silent, always-on, energy-efficient home AI server with full local control and optionally local LLM inference.

### How it works

A Mac Mini (M2 or M4) running macOS is one of the most popular community choices for a 24/7 OpenClaw host. OpenClaw runs natively on macOS (no WSL2 needed), and the Mac Mini's Apple Silicon chip provides excellent single-threaded Node.js performance with very low power draw (~6–12W idle). The agent runs as a persistent process (or launchd daemon) and is accessible via the local network or a tunnel (Tailscale, Cloudflare Tunnel, ngrok). Cron jobs trigger scheduled tasks (heartbeats, daily briefings). For fully local LLM inference, Apple's MLX framework can run open-weight models directly on the unified memory.

Community reports (Reddit r/macmini, dev.to) confirm the Mac Mini as the go-to "always-on AI server" for the OpenClaw ecosystem, with users running multi-agent systems (8+ specialized agents), email monitoring, calendar management, blog publishing, and research automation.

### Getting Started

1. Prerequisites: Mac Mini M2 or M4 (8GB RAM minimum; 16GB+ recommended for local models), macOS, Node.js 22+.
2. Install OpenClaw:
   ```
   git clone https://github.com/openclaw/openclaw.git
   cd openclaw
   pnpm install && pnpm ui:build && pnpm build
   openclaw onboard
   ```
3. Configure your LLM provider API key (Claude, OpenAI, Gemini) or set up local inference via [Ollama](https://ollama.com) or Apple MLX.
4. Install the gateway as a launchd service for auto-start on boot:
   ```
   openclaw gateway install
   ```
5. Set up cron jobs for scheduled tasks:
   ```
   # Heartbeat every 30 min during waking hours
   */30 8-23 * * * openclaw cron run heartbeat
   # Daily briefing at 9 AM
   0 9 * * * openclaw cron run daily-briefing
   ```
6. For remote access, use [Tailscale](https://tailscale.com) (free for personal use) or [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) to expose the gateway securely without opening router ports.
7. Enable **Prevent computer from sleeping automatically** in System Settings → Energy Saver.

### Cost

- **Hardware:** Mac Mini M2 (8GB) ~$599 new / ~$350–450 used. M4 (16GB) ~$799.
- **Electricity:** ~6–12W idle = ~$5–10/year at average US rates — essentially free to run.
- **AI API costs:** Claude/OpenAI as usual, or $0 with local Ollama/MLX models.
- **Break-even vs cloud:** Pays for itself vs a $10/month VPS in ~3–4 years; vs $50/month AWS in ~1 year.

### Pros

- Silent, ultra-low-power (6–12W idle) — can run 24/7 on a desk without noise or meaningful electricity cost.
- Full macOS environment: native Node.js, no WSL2 friction, launchd for reliable auto-start on boot.
- Apple Silicon (M2/M4) unified memory enables local LLM inference via Ollama or MLX — run agents with zero API costs and full privacy.
- All data stays on your hardware — strongest privacy posture of any option.
- Can run 8+ specialized agents simultaneously on a single M4 Mini (community validated on Reddit).
- Deep Apple ecosystem integration: iMessage, Calendar, Reminders, Shortcuts accessible to agents.
- One-time hardware cost; no recurring hosting fees.

### Cons

- Upfront hardware cost ($350–800) vs $5–10/month cloud.
- Requires home network to stay up — power outages, ISP downtime, or router issues kill the agent.
- Remote access requires a tunnel (Tailscale/Cloudflare) or port forwarding — adds setup complexity.
- Running large local LLMs requires 16GB+ RAM (M4 Pro/Max for serious inference); base M2/M4 8GB is limited to smaller models.
- No managed backups — you must set up Time Machine or rsync yourself.
- Security is your responsibility: no managed firewall, no automatic CVE patching.

### Key Links

- [How I Set Up an AI Agent That Runs 24/7 on a Mac Mini (dev.to)](https://dev.to/maxxmini/how-i-set-up-an-ai-agent-that-runs-247-on-a-mac-mini-openclaw-cron-jobs-5g72)
- [Reddit r/macmini: Using my Mac Mini as a dedicated AI agent host](https://www.reddit.com/r/macmini/comments/1qzxvcz/using_my_mac_mini_as_a_dedicated_ai_agent_host/)
- [From Clawdbot to OpenClaw: Why Mac Mini Became the Go-To Local AI Host (UGREEN)](https://us.ugreen.com/blogs/docking-stations/why-mac-mini-became-the-go-to-local-ai-host)
- [Why I Ditched OpenClaw and Built a More Secure AI Agent on Blink Mac Mini (Coder.com)](https://coder.com/blog/why-i-ditched-openclaw-and-built-a-more-secure-ai-agent-on-blink-mac-mini)
- [Install OpenClaw on macOS Apple Silicon Without Errors (Markaicode)](https://markaicode.com/install-openclaw-macos-apple-silicon/)

---

## Windows PC (Self-Hosted via WSL2)

**Best for:** Windows users who want to self-host on existing hardware without buying a Mac or paying for cloud hosting.

### How it works

OpenClaw does not support native Windows installation — it relies on Linux system services (POSIX process management, Unix sockets, WhatsApp Web protocol). The official solution is **WSL2 (Windows Subsystem for Linux)** with Ubuntu, which provides a full Linux kernel running inside Windows with near-native performance. The OpenClaw CLI and gateway run entirely inside the WSL2 Ubuntu environment. The Web UI is accessible from Windows browsers at `http://localhost:18789` (with a portproxy rule if localhost forwarding fails). A Windows Task Scheduler entry auto-starts the WSL2 gateway service on Windows login.

### Getting Started

1. Prerequisites: Windows 10 (version 2004+) or Windows 11, Administrator access, 8GB+ RAM (4GB minimum), 10GB+ free disk space.
2. Install WSL2 + Ubuntu (from PowerShell as Admin):
   ```
   wsl --install -d Ubuntu-24.04
   ```
3. Enable systemd inside WSL2 (required for gateway service):
   ```
   sudo tee /etc/wsl.conf >/dev/null <<'EOF'
   [boot]
   systemd=true
   EOF
   wsl --shutdown
   ```
4. Inside WSL2, install Node.js 22 and OpenClaw:
   ```
   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
   sudo apt install -y nodejs
   git clone https://github.com/openclaw/openclaw.git
   cd openclaw && pnpm install && pnpm ui:build && pnpm build
   openclaw onboard
   ```
5. Install the gateway as a systemd service and enable auto-start:
   ```
   openclaw gateway install
   systemctl --user enable openclaw-gateway
   ```
6. Auto-start on Windows boot via Task Scheduler:
   - Open Task Scheduler → Create Basic Task → Trigger: **At log on**
   - Action: Start a program → `wsl.exe` → Arguments: `-d Ubuntu -e sudo systemctl start openclaw-gateway`
7. If `http://localhost:18789` doesn't load from Windows, add a portproxy rule (PowerShell as Admin):
   ```
   $wslIp = (wsl -d Ubuntu -- hostname -I).Trim().Split(" ")[0]
   netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=18789 connectaddress=$wslIp connectport=18789
   ```
8. Performance tip: store all OpenClaw files inside the WSL2 filesystem (`/home/username/`), not on `/mnt/c/` — cross-filesystem access is 10–20x slower.
9. Limit WSL2 resource usage by creating `C:\Users\YourName\.wslconfig`:
   ```
   [wsl2]
   memory=4GB
   processors=2
   swap=2GB
   ```

### Cost

- **Hardware:** Uses your existing Windows PC — no additional hardware cost.
- **Electricity:** A desktop PC draws 50–150W idle vs 6–12W for a Mac Mini — meaningfully higher if running 24/7.
- **AI API costs:** Claude/OpenAI/Gemini as usual.

### Pros

- Uses hardware you already own — zero additional hardware cost.
- WSL2 provides a genuine Linux environment with near-native performance; most Linux guides apply directly.
- Full control over data, no cloud dependency, no recurring hosting fees.
- Windows Task Scheduler + systemd combination gives reliable auto-start on boot.
- Can run Ollama for local LLM inference on Windows GPU (NVIDIA CUDA supported in WSL2).
- Windows Defender exclusions and `.wslconfig` resource caps give reasonable control over system impact.

### Cons

- WSL2 is required — native Windows install is not supported; adds setup friction vs macOS or Linux.
- WSL2 IP changes on restart, requiring portproxy rules to be refreshed (automate via Task Scheduler).
- Gateway won't auto-start after reboot without explicit Task Scheduler setup — easy to miss.
- WhatsApp QR code rendering can fail in Windows terminals; requires `--use-web-qr` flag or terminal font adjustment.
- High idle power draw if running 24/7 on a desktop PC (50–150W) vs Mac Mini (6–12W) or cloud VPS.
- Windows Defender can flag WSL2 processes; requires exclusions to avoid performance degradation.
- Security hardening is manual — bind gateway to `127.0.0.1`, use strong auth tokens, update regularly to patch CVEs.

### Key Links

- [Official OpenClaw Windows (WSL2) Documentation](https://docs.openclaw.ai/platforms/windows)
- [Deploy OpenClaw on Windows via WSL2 in 25 Minutes (Markaicode)](https://markaicode.com/deploy-openclaw-windows-wsl2/)
- [How to Use OpenClaw in Windows: Complete Setup Guide (Snaplama)](https://www.snaplama.com/blog/how-to-use-openclaw-in-windows-complete-setup-guide)
- [How to Install OpenClaw on Windows 11 in 15 Minutes (Markaicode)](https://markaicode.com/install-openclaw-windows-11/)
- [Self-Hosting OpenClaw: The Complete Guide (Hivelocity)](https://www.hivelocity.net/kb/self-hosting-openclaw-guide/)
- [How to Run OpenClaw Safely Across Platforms (Knolli)](https://www.knolli.ai/post/how-to-run-openclaw-safely)

---

## Hosting Options Comparison

| Option                | Cost/month          | Setup Difficulty | Privacy  | Always-On       | Best For                            |
| --------------------- | ------------------- | ---------------- | -------- | --------------- | ----------------------------------- |
| **Railway**           | $5–10 + API         | ⭐ Easiest       | Cloud    | ✅ Yes (Hobby+) | Quickest start, public URL          |
| **Hostinger VPS**     | $5–8 + API          | ⭐⭐ Easy        | Cloud    | ✅ Yes          | Full Linux control, low cost        |
| **AWS + Bedrock**     | $20–80 + usage      | ⭐⭐⭐⭐ Complex | Cloud    | ✅ Yes          | Enterprise, compliance, multi-model |
| **Mac Mini**          | $0 + API (after HW) | ⭐⭐ Easy        | ✅ Local | ✅ Yes          | Best home server, local LLMs        |
| **Windows PC (WSL2)** | $0 + API            | ⭐⭐⭐ Moderate  | ✅ Local | ⚠️ Needs config | Existing hardware, no extra cost    |

---

# Use Cases

- https://github.com/hesamsheikh/awesome-openclaw-usecases
- [Matthew Berman Use Case Prompts](https://gist.github.com/mberman84/63163d6839053fbf15091238e5ada5c2) + [SOUL.md](https://gist.github.com/mberman84/cd6924c7058ba5251a773dac177ae756) + [IDENTITY.md](https://gist.github.com/mberman84/a128371ffb1fc28554f515905a8bddcd) + [PRD.md](https://gist.github.com/mberman84/5ccf2085d0049581b4675f7fe64e9b87)

# Tools

## 1. openclaw

- REPO: https://github.com/openclaw/openclaw
- Website: https://openclaw.ai/
- Docs: https://docs.openclaw.ai/
- Description: The original OpenClaw personal AI assistant — the core runtime, Gateway, CLI, and companion apps that the entire ecosystem is built on. See the full entry [#18 openclaw](#18-openclaw) above for complete details.

## 2. clawdeck

- REPO: https://github.com/clawdeckio/clawdeck
- Website: https://clawdeck.io
- Description: Open source kanban-style mission control dashboard for managing, monitoring, and orchestrating OpenClaw agents. Track tasks, assign work to agents, and collaborate asynchronously. Hosted at clawdeck.io or self-hostable. See the full entry [#16 clawdeck](#16-clawdeck) above for complete details.

## 3. crabwalk

- REPO: https://github.com/luccast/crabwalk
- Description: A tool in the OpenClaw ecosystem (see repo for details).

## 4. ClawControl

- REPO: https://github.com/jakeledwards/ClawControl
- Description: A cross-platform desktop and mobile client for OpenClaw AI assistant. Built with Electron, React, and TypeScript.

# Skills

Below are sites and resource collections of skills one can use

- https://github.com/openclaw/clawhub + https://clawhub.ai/ - The public skill registry for OpenClaw — publish, version, search, and install text-based agent skills (SKILL.md plus supporting files). See the full entry [#15 clawhub](#15-clawhub) above for complete details.
- https://github.com/VoltAgent/awesome-openclaw-skills - A curated list of awesome skills for OpenClaw agents.
- https://github.com/seqis/OpenClaw-Skills-Converted-From-Claude-Code

# Security/Monitoring

Below are sites and resources for securing and monitoring

- https://github.com/SeyZ/clawbands
- https://github.com/backbay-labs/clawdstrike
- https://github.com/manish-raana/openclaw-mission-control
- https://github.com/tugcantopaloglu/openclaw-dashboard
- https://github.com/mudrii/openclaw-dashboard
- https://github.com/Light-Heart-Labs/Lighthouse-AI
- https://github.com/ucsandman/DashClaw
- https://github.com/jontsai/openclaw-command-center
- https://github.com/vivekchand/clawmetry

# Operations/Runbooks

- [openclaw-runbook](https://github.com/digitalknk/openclaw-runbook)
- [peteromallet/dataclaw](https://github.com/peteromallet/dataclaw)

# Additional Sources

- https://www.reddit.com/r/clawdbot/comments/1r6xqaq/top_openclaw_alternatives_worth_actually_trying/
