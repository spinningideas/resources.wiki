# Anthropic AI Offerings - Reference Guide

A complete written reference for the Anthropic interactive guide. Mirrors every page and content module in the app: the company, its products, models, **Claude Cowork**, **Claude Code** and all of its primitives (sub-agents, hooks, MCP, checkpoints, background tasks, memory, headless mode, extended thinking), plus **plugins**, **skills**, **slash commands**, and a curated resources index.

---

## Table of contents

1. [Anthropic - the company](#anthropic--the-company)
2. [Products & surfaces](#products--surfaces)
3. [Models](#models)
4. [Claude Cowork](#claude-cowork)
5. [Claude Code](#claude-code)
6. [Plugins](#plugins)
7. [Skills](#skills)
8. [Slash commands](#slash-commands)
9. [Resources](#resources)

---

## Anthropic - the company

**Anthropic** - AI safety and research company building reliable, interpretable, steerable AI.

- **Founded:** 2021
- **Headquarters:** San Francisco, CA

**Mission.** Anthropic's mission is to ensure that humanity safely navigates the transition through transformative AI. The company builds frontier AI systems and studies their safety properties so the technology benefits society.

**Key links**

- [Company](https://www.anthropic.com/company)
- [Research](https://www.anthropic.com/research)
- [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)
- [Acceptable Use Policy](https://www.anthropic.com/legal/aup)

---

## Products & surfaces

Anthropic ships Claude across consumer chat, a developer API, an agentic coding tool, the Agent SDK, the major hyperscalers, and a desktop agentic surface for knowledge work.

### Claude.ai - Consumer

**Tagline:** Your everyday thinking partner for writing, learning, and analysis.

Claude.ai is the consumer chat product. It supports text + image input, file uploads, web search, **Projects** (persistent context for collections of work), **Artifacts** (interactive documents, code, and apps generated inline), and connectors to Google Drive, Gmail, Calendar, GitHub, and more.

**Key features**

- Conversations with Opus, Sonnet, and Haiku
- Artifacts - interactive code, docs, diagrams, and mini apps
- Projects - persistent knowledge & instructions
- File uploads (PDFs, spreadsheets, images, code)
- Web search and citations
- Connectors: Drive, Gmail, GitHub, Jira, etc.
- Voice mode (mobile)
- Computer use (research preview)

**Plans**

| Plan | Price | Notes |
|---|---|---|
| Free | $0 | Daily limits, latest Sonnet |
| Pro | $20/mo | More usage, Projects, Opus access |
| Max | $100–$200/mo | Highest limits, priority access |
| Team | $25/user/mo | Shared Projects, central billing |
| Enterprise | Custom | SSO, audit logs, SCIM, expanded context |

**Links:** [Open Claude.ai](https://claude.ai) · [Pricing](https://www.anthropic.com/pricing) · [Help Center](https://support.claude.com/)

---

### Claude API - Developer

**Tagline:** REST API at `api.anthropic.com` for building with Claude models.

The Claude API gives programmatic access to every Claude model plus higher-level managed agents. Available APIs include Messages (chat completions), Message Batches (50% discount async), Token Counting, Models, Files, Embeddings (beta), and the Managed Agents API.

**Key features**

- Messages API - primary chat endpoint
- Message Batches API - 50% cost reduction, async
- Tool use / function calling
- Vision (image input)
- Extended thinking (Sonnet/Haiku) and adaptive thinking (Opus)
- Prompt caching - up to 90% cost savings
- Files API and PDF support
- Service tiers: Standard, Priority, Batch
- Citations, Computer Use (beta), Code Execution (beta)

**Links:** [API Overview](https://docs.claude.com/en/api/overview) · [Get Started](https://docs.claude.com/en/docs/get-started) · [Console](https://console.anthropic.com) · [Pricing](https://www.anthropic.com/pricing#api)

---

### Claude Code - Developer

**Tagline:** Agentic coding in your terminal, IDE, and CI.

Claude Code is Anthropic's AI-powered coding assistant. It understands entire codebases, edits multiple files, runs commands, browses the web, executes long-horizon tasks, and integrates with GitHub, GitLab, VS Code, JetBrains, Bedrock, Vertex, and the Agent SDK.

**Key features**

- Terminal CLI + IDE extensions (VS Code, JetBrains)
- GitHub & GitLab integration (PR review, `@claude` mentions)
- Sub-agents and headless mode
- Plugins, Skills, Slash commands, Hooks, MCP
- Background tasks, checkpoints, planning mode
- Agent SDK for building your own agents

**Links:** [Overview](https://docs.claude.com/en/docs/claude-code/overview) · [Quickstart](https://docs.claude.com/en/docs/claude-code/quickstart) · [What's New](https://docs.claude.com/en/docs/claude-code/whats-new)

See the full [Claude Code](#claude-code) section below.

---

### Cloud Platforms - Developer

**Tagline:** Run Claude on AWS Bedrock, Google Vertex AI, and Microsoft Foundry.

Claude models are first-class citizens on AWS Bedrock, GCP Vertex AI, and Microsoft Foundry - letting enterprises consume Claude under existing cloud contracts, data-residency, and governance.

**Key features**

- AWS Bedrock - Claude Opus/Sonnet/Haiku
- Google Cloud Vertex AI
- Microsoft Foundry
- Regional availability for data residency
- Native IAM, VPC, KMS integration

**Links:** [Bedrock](https://aws.amazon.com/bedrock/claude/) · [Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude) · [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry)

---

### Claude Agent SDK - Developer

**Tagline:** Build production agents on the same runtime as Claude Code.

The Agent SDK (TypeScript and Python) exposes the orchestration loop powering Claude Code: tool execution, sub-agents, hooks, MCP servers, sandboxed bash, file edits, and streaming. Use it to build coding agents, research agents, customer-support agents, and more.

**Key features**

- Python and TypeScript SDKs
- Built-in tools: Bash, Read, Edit, Glob, Grep, WebFetch
- Sub-agent spawning and parallel execution
- MCP server hosting
- Streaming events & hooks

**Links:** [Agent SDK Docs](https://docs.claude.com/en/docs/claude-code/agent-sdk/overview) · [GitHub](https://github.com/anthropics/claude-code-sdk-python)

---

### Claude Cowork - Consumer

**Tagline:** Anthropic's agentic AI for knowledge work - beyond the chat box.

Claude Cowork brings the same agentic architecture that powers Claude Code into Claude Desktop, for non-coding knowledge work. Describe an outcome, step away, and come back to a finished deliverable: a formatted spreadsheet, a slide deck, an organized folder, a research synthesis. Cowork runs locally on your Mac or Windows machine, executes code in an isolated VM, edits real files in folders you grant it, and can run on a schedule.

**Key features**

- Agentic Tasks mode inside Claude Desktop
- Direct local file read/write in folders you connect
- Sub-agent coordination & parallel workstreams
- Excel with working formulas, PowerPoint, formatted docs
- Scheduled & recurring tasks via `/schedule`
- Projects: persistent workspace + memory + instructions
- Mobile assignment (Pro/Max) - message from phone, Claude works on desktop
- Plugins: skills + connectors + sub-agents in one bundle
- Isolated VM for shell/code, layered permissions, deletion protection

**Links:** [Cowork product page](https://www.anthropic.com/product/claude-cowork) · [Get started (Help Center)](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork) · [Download Claude Desktop](https://claude.com/download)

See the dedicated [Claude Cowork](#claude-cowork) section for full coverage.

---

## Models

Three frontier tiers, all with 200K-token context (Sonnet has a 1M-token beta).

### Claude Opus 4.7 - Flagship

Most capable generally available model. Step-change improvement in agentic coding over Opus 4.6. Best for complex reasoning, multi-hour autonomous coding, and research.

| Field | Value |
|---|---|
| API id | `claude-opus-4-7` |
| Input | $5 / MTok |
| Output | $25 / MTok |
| Context | 200K tokens |
| Thinking | Adaptive thinking |
| Highlights | Frontier coding · Deep reasoning · Long-horizon agents |

### Claude Sonnet 4.6 - Balanced

Best combination of speed and intelligence. The default workhorse for most production workloads.

| Field | Value |
|---|---|
| API id | `claude-sonnet-4-6` |
| Input | $3 / MTok |
| Output | $15 / MTok |
| Context | 200K tokens (1M beta) |
| Thinking | Extended + adaptive |
| Highlights | Production default · Strong coding · Tool use |

### Claude Haiku 4.5 - Fast

Fastest model with near-frontier intelligence. Ideal for high-volume classification, extraction, and latency-sensitive UX.

| Field | Value |
|---|---|
| API id | `claude-haiku-4-5` |
| Input | $1 / MTok |
| Output | $5 / MTok |
| Context | 200K tokens |
| Thinking | Extended thinking |
| Highlights | Lowest latency · Cheapest · High throughput |

---

## Claude Cowork

> Anthropic's agentic AI for knowledge work - beyond the chat box.

Claude Cowork brings Claude Code's agentic architecture into Claude Desktop for non-coding work. You describe an outcome - a polished spreadsheet, a slide deck, an organized folder, a research synthesis - and Claude plans, breaks the work into subtasks, runs code in an isolated VM on your machine, edits real files in folders you've granted access to, and returns a finished deliverable. Pair it with **Projects** for persistent workspaces, and `/schedule` for tasks that run on a cadence.

### Availability

- **Plans:** Pro · Max · Team · Enterprise
- **Platforms:** Claude Desktop for macOS · Claude Desktop for Windows
- **Heads up:** Web and mobile clients can *assign* tasks (Pro/Max), but Cowork itself runs on your desktop.

### How a task runs

1. **Plan** - Claude analyzes your request and proposes an approach you can review or steer.
2. **Decompose** - Complex work is broken into subtasks, with sub-agents spawned in parallel where useful.
3. **Execute** - Shell commands and code run inside an isolated virtual machine on your computer.
4. **Edit your files** - Claude reads & writes real files in the folders you've connected - no manual upload/download.
5. **Deliver** - Polished outputs land in your filesystem. Step away mid-task and come back to results.

### Capabilities

| Capability | Detail |
|---|---|
| Direct local file access | Read & write files in folders you've explicitly connected. |
| Sub-agent coordination | Parallel workstreams for complex, multi-faceted tasks. |
| Professional outputs | Excel with working VLOOKUP & conditional formatting, PowerPoint decks, formatted Word docs. |
| Long-running tasks | Extended execution without conversation timeouts or context limits. |
| Scheduled tasks | Run on demand or automatically on a cadence - type `/schedule` in any task. |
| Projects | Persistent workspaces with their own files, links, instructions, and memory. |
| Mobile assignment | Pro & Max users can message from their phone; Claude works on the desktop and replies in-thread. |
| Plugins | Bundle skills, MCP connectors, and sub-agents to specialize Claude for your role or team. |

### Use cases

**File & document management**
- Organize a Downloads folder by type and date
- Drop receipts in a folder, get back a formatted expense report
- Batch-rename files with consistent `YYYY-MM-DD` patterns

**Research & analysis**
- Synthesize web searches, papers, and notes into a coherent report
- Extract themes and action items from meeting transcripts
- Surface patterns across journals or research files

**Document creation**
- Build Excel models with working formulas and multi-tab structure
- Turn rough notes into a presentation
- Convert voice memos and scattered notes into polished reports

**Data & analysis**
- Outlier detection, cross-tabulation, time-series analysis
- Generate charts directly from your data
- Clean and transform messy datasets

### Steering Claude - three layers of instructions

| Scope | Detail |
|---|---|
| Global | Set in **Settings > Cowork**. Applies to every session - tone, formatting, role context. |
| Folder | Per-folder context loaded when you connect a folder. Claude can update these mid-session. |
| Projects | Project-scoped instructions and memory for recurring or long-running work. |

### Permissions & security

- **Code execution isolation** - Shell & code Claude writes runs inside an isolated VM, separate from your OS.
- **Controlled file access** - Claude can only touch folders you've explicitly connected.
- **Network egress permissions** - Claude follows your egress settings (note: web search & MCPs can bypass - admins can disable them).
- **Deletion protection** - Permanent deletes require an explicit Allow prompt.
- **Local conversation history** - Cowork stores history on your computer; not subject to Anthropic's retention timeframe.
- **OpenTelemetry monitoring** - Team & Enterprise admins can monitor Cowork activity via OTel (not a substitute for audit logs).

### Current limitations

- Memory currently only persists inside Projects, not across standalone sessions
- Sessions and artifacts can't be shared with others
- Desktop app must remain open and the computer awake for tasks to run
- Cowork activity is **not** captured in Audit Logs, Compliance API, or Data Exports - don't use for regulated workloads
- Cowork consumes more usage than standard chat

### Cowork links

- [Cowork product page](https://www.anthropic.com/product/claude-cowork)
- [Get started guide](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [Use Cowork safely](https://support.claude.com/en/articles/13364135-using-cowork-safely)
- [Cowork for Team & Enterprise](https://support.claude.com/en/articles/13455879-cowork-for-team-and-enterprise-plans)
- [Schedule recurring tasks](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)
- [Assign tasks from anywhere](https://support.claude.com/en/articles/13947068-assign-tasks-to-claude-from-anywhere-in-cowork)
- [Use plugins in Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork)
- [Organize tasks with Projects](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-cowork)
- [Monitor with OpenTelemetry](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)
- [Download Claude Desktop](https://claude.com/download)

---

## Claude Code

Claude Code is an agentic coding assistant that runs in your terminal, IDE, web, and CI. It reads and edits your codebase, executes commands, calls tools, and ships work end-to-end.

**Install**

```bash
npm install -g @anthropic-ai/claude-code
```

### Surfaces

| Surface | Description |
|---|---|
| Terminal CLI | Run `claude` in any repo. Interactive REPL or headless `claude -p`. |
| VS Code extension | First-class editor integration with diff review and inline edits. |
| JetBrains plugin | IntelliJ, PyCharm, GoLand, WebStorm support. |
| GitHub Actions | `@claude` mentions in issues/PRs, auto code review, background tasks. |
| GitLab CI | MR review, pipeline-driven agents. |
| Web & Mobile | Claude Code on the web for cloud sessions. |
| Agent SDK | Embed the same runtime in your own apps. |

### Core primitives

#### Sub-agents

Spawn focused, isolated agents for parallel or specialized work. Sub-agents have their own context window, system prompt, and tool allowlist. Define them in `.claude/agents/*.md` with YAML frontmatter (`name`, `description`, `tools`). Claude delegates to them automatically based on the description, or you invoke explicitly with `> use the code-reviewer subagent`.

→ <https://docs.claude.com/en/docs/claude-code/sub-agents>

#### Hooks

Shell commands that fire on lifecycle events. Hooks let you run scripts on **PreToolUse**, **PostToolUse**, **UserPromptSubmit**, **Stop**, **SubagentStop**, and **Notification** events. Great for auto-formatting, blocking dangerous commands, or sending desktop notifications.

→ <https://docs.claude.com/en/docs/claude-code/hooks>

#### Model Context Protocol (MCP)

Open protocol for connecting tools, data, and prompts to Claude. MCP is Anthropic's open standard for AI tool integration. Claude Code can connect to any MCP server (Postgres, Sentry, Linear, Figma, Playwright, Stripe, etc.) and expose your own server's tools, resources, and prompts.

→ <https://modelcontextprotocol.io>

#### Checkpoints

Snapshot and rewind your working tree. Claude Code automatically checkpoints your repo before risky operations so you can `/rewind` to a known-good state.

→ <https://docs.claude.com/en/docs/claude-code/checkpoints>

#### Background tasks

Long-running jobs that survive your session. Kick off builds, migrations, or test suites in the background and let Claude monitor and react to results.

→ <https://docs.claude.com/en/docs/claude-code/background-tasks>

#### CLAUDE.md memory

Persistent project, user, and team memory. `CLAUDE.md` files at the project, user (`~/.claude/CLAUDE.md`), and enterprise level provide persistent context - coding conventions, architecture notes, do's and don'ts.

→ <https://docs.claude.com/en/docs/claude-code/memory>

#### Headless mode

Scriptable, non-interactive execution. `claude -p "refactor the auth module"` runs non-interactively. Combine with `--output-format json` for piping into CI, cron, or other agents.

→ <https://docs.claude.com/en/docs/claude-code/headless>

#### Extended thinking

Trigger deeper reasoning with magic words. Use `think`, `think hard`, `think harder`, or `ultrathink` in prompts to allocate more thinking budget on Sonnet/Haiku.

→ <https://docs.claude.com/en/docs/claude-code/extended-thinking>

---

## Plugins

> Plugins package commands, sub-agents, hooks, and MCP servers into one shareable, installable unit.

### What's inside a plugin

- Slash commands (`commands/*.md`)
- Sub-agents (`agents/*.md`)
- Skills (`skills/<name>/SKILL.md`)
- Hooks (`hooks/hooks.json`)
- MCP servers (`.mcp.json`)
- A `plugin.json` manifest

### Lifecycle

| Step | Command |
|---|---|
| Add a marketplace | `/plugin marketplace add user-or-org/repo` |
| Browse plugins | `/plugin` |
| Install | `/plugin install plugin-name@marketplace` |
| Update | `/plugin update plugin-name` |
| Uninstall | `/plugin uninstall plugin-name` |

### Use cases

- Standardize team workflows (review, deploy, release)
- Distribute domain expertise (security, accessibility, perf)
- Bundle MCP integrations with their helper commands
- Onboard new engineers with a single install

**Links:** [Plugins docs](https://docs.claude.com/en/docs/claude-code/plugins) · [Plugin marketplaces](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)

---

## Skills

> Skills are folders of instructions, scripts, and resources that teach Claude how to do specialized tasks. Claude auto-discovers them and loads only what it needs.

### Folder structure

| File | Purpose |
|---|---|
| `SKILL.md` | **Required.** YAML frontmatter (`name`, `description`) + markdown instructions. |
| `scripts/*` | Optional executables Claude can call (Python, Node, Bash…). |
| `references/*` | Optional docs Claude can read on demand. |
| `assets/*` | Templates, fonts, icons, schemas. |

### Discovery

- Personal: `~/.claude/skills/<name>/`
- Project: `.claude/skills/<name>/`
- Plugin-bundled: `<plugin>/skills/<name>/`
- Live change detection - edits hot-reload
- Nested directories scanned automatically

### Bundled skills

- **pdf** - read & generate PDFs
- **docx** - Word document authoring
- **xlsx** - spreadsheet creation
- **pptx** - slide decks
- **artifacts-builder** - produce Claude artifacts

### Example frontmatter

```markdown
---
name: brand-guidelines
description: Apply ACME brand voice, colors, and typography to any deliverable. Use when writing marketing copy or designing visuals.
---
```

→ <https://docs.claude.com/en/docs/claude-code/skills>

---

## Slash commands

> Slash commands are reusable prompts. Built-in commands control the session; custom commands live in `.claude/commands/` (project) or `~/.claude/commands/` (personal).

### Built-in commands

| Command | Description |
|---|---|
| `/help` | Show all available commands |
| `/clear` | Clear conversation history |
| `/compact` | Summarize and compact context |
| `/model` | Switch active model |
| `/agents` | Manage sub-agents |
| `/plugin` | Manage plugins & marketplaces |
| `/mcp` | Manage MCP servers |
| `/hooks` | Configure lifecycle hooks |
| `/permissions` | Tool & path permissions |
| `/review` | Code-review the current diff |
| `/pr_comments` | Address PR review comments |
| `/init` | Bootstrap a `CLAUDE.md` |
| `/cost` | Show session token spend |
| `/login` | Authenticate |
| `/logout` | Sign out |
| `/rewind` | Restore an earlier checkpoint |
| `/resume` | Resume a previous conversation |
| `/ide` | Connect to your IDE |
| `/vim` | Toggle vim keybindings |
| `/config` | Open settings |

### Custom command example

```markdown
---
allowed-tools: Bash(git:*), Read, Edit
argument-hint: <branch-name>
description: Create a release branch and bump version
---

Create a new release branch named `release/$1`, bump package.json,
and open a PR against main.
```

→ <https://docs.claude.com/en/docs/claude-code/slash-commands>

---

## Resources

### Anthropic

- [Anthropic - Company](https://www.anthropic.com)
- [Research](https://www.anthropic.com/research)
- [Responsible Scaling Policy](https://www.anthropic.com/news/anthropics-responsible-scaling-policy)
- [Acceptable Use Policy](https://www.anthropic.com/legal/aup)
- [Trust Center](https://trust.anthropic.com)

### Claude

- [Claude.ai](https://claude.ai)
- [Pricing](https://www.anthropic.com/pricing)
- [Help Center](https://support.claude.com)

### API

- [API Overview](https://docs.claude.com/en/api/overview)
- [Get Started](https://docs.claude.com/en/docs/get-started)
- [Models Overview](https://docs.claude.com/en/docs/about-claude/models/overview)
- [Console](https://console.anthropic.com)

### Claude Code

- [Claude Code Overview](https://docs.claude.com/en/docs/claude-code/overview)
- [Quickstart](https://docs.claude.com/en/docs/claude-code/quickstart)
- [Sub-agents](https://docs.claude.com/en/docs/claude-code/sub-agents)
- [Plugins](https://docs.claude.com/en/docs/claude-code/plugins)
- [Plugin Marketplaces](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)
- [Skills](https://docs.claude.com/en/docs/claude-code/skills)
- [Slash Commands](https://docs.claude.com/en/docs/claude-code/slash-commands)
- [Hooks](https://docs.claude.com/en/docs/claude-code/hooks)
- [Memory (CLAUDE.md)](https://docs.claude.com/en/docs/claude-code/memory)
- [Settings](https://docs.claude.com/en/docs/claude-code/settings)
- [Agent SDK](https://docs.claude.com/en/docs/claude-code/agent-sdk/overview)

### MCP

- [Model Context Protocol](https://modelcontextprotocol.io)
- [MCP Spec](https://modelcontextprotocol.io/specification)

### Cloud

- [AWS Bedrock - Claude](https://aws.amazon.com/bedrock/claude/)
- [Vertex AI - Claude](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude)
- [Microsoft Foundry](https://azure.microsoft.com/en-us/products/ai-foundry)

### Community

- [Anthropic on GitHub](https://github.com/anthropics)
- [Claude Code GitHub](https://github.com/anthropics/claude-code)

### Cowork

- [Claude Cowork - product page](https://www.anthropic.com/product/claude-cowork)
- [Get started with Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [Use Cowork safely](https://support.claude.com/en/articles/13364135-using-cowork-safely)
- [Cowork for Team & Enterprise](https://support.claude.com/en/articles/13455879-cowork-for-team-and-enterprise-plans)
- [Schedule recurring tasks in Cowork](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-cowork)
- [Assign tasks from anywhere](https://support.claude.com/en/articles/13947068-assign-tasks-to-claude-from-anywhere-in-cowork)
- [Use plugins in Cowork](https://support.claude.com/en/articles/13837440-use-plugins-in-cowork)
- [Organize tasks with Projects in Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-cowork)
- [Monitor Cowork with OpenTelemetry](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry)
- [Future of AI at Work - Cowork webinar](https://www.anthropic.com/webinars/future-of-ai-at-work-introducing-cowork)
