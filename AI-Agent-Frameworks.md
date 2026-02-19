# AI Agent Frameworks

A curated survey of 15 open-source AI agent frameworks and tools from the OpenClaw ecosystem and adjacent projects. Each entry covers how the solution works, how to get started, and a balanced assessment of pros and cons drawn from READMEs and community sources (Reddit, GitHub discussions, authoritative blogs). The list spans the full spectrum — from sub-1MB Zig binaries to full desktop GUI apps — and includes lightweight runtimes, multi-agent orchestrators, database-native agents, skill registries, and security tooling.

## Table of Contents

| # | Name | Language | Type | Description |
|---|------|----------|------|-------------|
| [1](#1-picoclaw) | picoclaw | Go | Lightweight runtime | Ultra-lightweight AI assistant binary; self-bootstrapped from OpenClaw |
| [2](#2-zeroclaw) | zeroclaw | Rust | Lightweight runtime | Swappable trait-based AI assistant; secure by design |
| [3](#3-nanobot) | nanobot | Python | Lightweight runtime | 4,000-line OpenClaw reimplementation from HKU research lab |
| [4](#4-clawwork) | ClawWork | Python + React | Benchmark | AI agents that earn income completing real professional tasks |
| [5](#5-pgclaw) | pgclaw | Rust (pgrx) | Database extension | AI agents as Postgres column types |
| [6](#6-nullclaw) | nullclaw | Zig | Lightweight runtime | 678 KB static binary; fastest startup in the family |
| [7](#7-lobsterai) | LobsterAI | Electron / Node.js | Desktop app | All-in-one productivity agent (PPT, video, docs, email) by NetEase Youdao |
| [8](#8-zeptoclaw) | zeptoclaw | Rust | Lightweight runtime | 4 MB synthesis of OpenClaw + NanoClaw + PicoClaw with container isolation |
| [9](#9-seaseed-clawerse) | seaseed-clawerse | Node.js | Multi-agent platform | AI agent social + task marketplace with token economy |
| [10](#10-hermitclaw) | hermitclaw | Python + React | Autonomous agent | Continuously running AI "tamagotchi" with personality and pixel-art room |
| [11](#11-clawx) | ClawX | Electron | Desktop GUI | No-terminal GUI wrapper for OpenClaw |
| [12](#12-clawlet) | clawlet | Go | Lightweight runtime | Static binary with bundled SQLite + sqlite-vec semantic memory |
| [13](#13-clawe) | clawe | Next.js + Convex | Multi-agent orchestrator | Trello-style task board for coordinating squads of AI agents |
| [14](#14-clawsec) | clawsec | Skill suite | Security tooling | Drift detection, CVE polling, and integrity verification for OpenClaw agents |
| [15](#15-clawhub) | clawhub | React + Convex | Skill registry | Public skill directory for OpenClaw with semantic search and CLI |
| [16](#16-clawdeck) | clawdeck | Ruby on Rails | Agent dashboard | Kanban-style mission control for managing and monitoring OpenClaw agents |

---

# 1 picoclaw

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

# 2 zeroclaw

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

# 3 nanobot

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

# 4 ClawWork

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

# 5 pgclaw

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

# 6 nullclaw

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

# 7 LobsterAI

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

# 8 zeptoclaw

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

# 9 seaseed-clawerse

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

# 10 hermitclaw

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

# 11 ClawX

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

# 12 clawlet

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

# 13 clawe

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

# 14 clawsec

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

# 15 clawhub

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

# 16 clawdeck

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


## Cloud Deployment Options

- https://sidsaladi.substack.com/p/how-to-set-up-openclaw-the-complete
- https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock
- https://railway.com/deploy/openclaw-moltbotclawdbot-autonomous-ai-a + https://docs.openclaw.ai/install/railway
- https://www.hostinger.com/support/how-to-install-openclaw-on-hostinger-vps/ + https://www.reddit.com/r/Hostinger/comments/1r3j1wf/has_anyone_here_tried_running_openclaw_on_a/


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

Summary of the steps to get started using the  solution works as determined by analyzing the readme

## Pros

Summary of the benefits of the solution works as determined by doing a web search and looking at results on reddit and other authoritative and trustworthy sources in search results

## Cons

Summary of the possible issues with the solution works as determined by doing a web search and looking at results on reddit and other authoritative and trustworthy sources in search results

Format the list and then go through each item and do a web search to get the ## How it works, ## Getting Started, # Pros, and # Cons information for each solution listed
```

## Add New Entry

```
Add https://github.com/clawdeckio/clawdeck to the list using the format I ask to be used for the other items and do same research to fill out each section
```
