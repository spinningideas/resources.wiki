## AI Assisted Development

Below are an ever changing list of tools that are AI Assisted Development Tools (ordered roughly by quality with "best" at top)

### AI Assisted Development IDE (Installable IDEs)

A curated list of top IDE and CLI tools for AI-assisted software development. Pricing reflects publicly listed individual/pro tiers as of April-2026 and can change; always verify pricing and details on the vendor site.

#### Orca (onorca)

- **Description:** Open-source Agent Development Environment (ADE) and worktree-first desktop application designed to run and orchestrate multiple CLI coding agents (Claude Code, OpenAI Codex, Gemini CLI, Cursor CLI, OpenCode) in parallel across isolated Git worktrees.
- **URL:** https://www.onorca.dev/
- **GitHub:** https://github.com/stablyai/orca
- **Platform & Integration:** Desktop application for macOS, Windows, and Linux, with built-in remote SSH development and companion mobile applications (iOS and Android).
- **Key Features:**
  - Worktree-first architecture: Runs each agent in its own isolated git worktree so separate agents can build features concurrently without branch or merge conflicts.
  - Ghostty-inspired terminal: Multi-pane terminal with horizontal, vertical, and nested splits for inspecting logs and running test commands alongside agent activity.
  - Built-in review tooling: In-app diff review, merge conflict resolver, pull request creator, and continuous integration pipeline status checks.
  - Embedded browser: In-app browser for immediate live UI testing and preview verification.
- **Free tier:** Yes - completely free and open-source under the MIT license.
- **Paid:** Custom pricing for enterprise management and support.

#### Verdent AI

- **Description:** Agentic coding suite and IDE that coordinates multiple parallel agents to plan, implement, and review software from natural language product goals. Includes Plan Mode, Eco Mode (unlimited lower-cost models without consuming credits), and Bring Your Own Key (BYOK) support.
- **URL:** https://www.verdent.ai/
- **Platform & Integration:** Standalone desktop IDE for macOS and Windows, plus extensions for VS Code and JetBrains IDEs.
- **Key Features:**
  - Parallel agent orchestration: Breaks high-level requirements into prioritized tasks and dispatches multiple agents to implement them concurrently.
  - Plan Mode & Autonomous Loop: Formulates architectural plans before editing code, handles testing and execution loops, and surfaces only critical decisions to the developer.
  - Multi-model frontier access: Supports Claude Opus/Sonnet, GPT-5.6, Gemini 3.1 Pro, Kimi K3, GLM-5.3, and DeepSeek-V4.
  - Eco Mode & BYOK: Unmetered usage on low-cost models without burning credits, plus options to bring custom API keys (BYOK) or bring custom agents (BYOA).
  - Remote dispatch: Integration with messaging platforms (Slack, Telegram) to assign coding tasks and receive progress updates on the go.
- **Free tier:** Yes - 7-day free trial with 100 credits, support for BYOK, and free cloud preview resources (1 Cloud app, 10 GB storage).
- **Paid:** Lite $5/mo (Eco Mode and low-cost models); Starter $19/mo (480 credits/mo); Pro $59/mo (1,500 credits/mo); Max $179/mo (4,500 credits/mo); Teams $20/user/mo; Enterprise custom. Flexible credit top-ups available with no markup on model provider costs.

#### OpenCode

- **Description:** Open-source, provider-agnostic AI coding agent that runs in the terminal, IDE, or desktop. Supports 75+ LLM providers via Models.dev (Claude, GPT, Gemini, local Ollama, etc.), includes LSP integration, multi-session parallel agents, and shareable session links. Privacy-first: no code or context stored by default.
- **URL:** https://opencode.ai
- **GitHub:** https://github.com/opencode-ai/opencode
- **VS Code integration:** Available as a VS Code extension, desktop beta, or terminal CLI. Install via `curl -fsSL https://opencode.ai/install | bash` or download from the site.
- **Free tier:** Yes - free and open source; use included free models or bring your own API keys.
- **Paid:** OpenCode Zen provides managed, benchmarked models for coding agents (custom pricing).

#### Devin Desktop (formerly Windsurf / Codeium)

- **Description:** Agent-native IDE by Cognition (rebranded from Windsurf). Designed for managing fleets of local and cloud agents from one surface. Features "Cascade" multi-step agent, Supercomplete, Tab-to-Ship completions, deep context awareness, and all major model providers with effortless cloud handoff.
- **URL:** https://devin.ai/desktop
- **Download:** https://devin.ai/download
- **Free tier:** Yes - Free plan with light agent quota, unlimited inline edits, and unlimited Tab completions.
- **Paid:** Pro $20/mo; Max $200/mo; Teams $80/mo minimum + $40/mo per full seat; Enterprise custom.

#### Cursor

- **Description:** AI-first code editor (VS Code fork) acquired by xAI / Grok. Features deep agent mode, multi-file edits, codebase indexing, and tab-completion powered by Grok models alongside other frontier providers (Claude, GPT, Gemini). Offers an agentic coding environment with native reasoning and tool-use capabilities.
- **URL:** https://cursor.com
- **Free tier:** Yes - Hobby plan with limited slow requests and 2 weeks Pro trial.
- **Paid:** Pro ~$20/mo; Business ~$40/user/mo; Ultra ~$200/mo.

#### OpenAI Codex

- **Description:** OpenAI's coding agent integrated directly into VS Code, Cursor, Windsurf, JetBrains, and other VS Code-compatible editors. Provides an inline panel for chat, multi-file edits, and previews using context from opened files; can also delegate larger tasks to Codex in the cloud and review results without leaving the editor.
- **URL:** https://developers.openai.com/codex/ide
- **VS Code integration:** Install the [Codex extension](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) from the Marketplace or run `code --install-extension openai.chatgpt`. Sign in with a ChatGPT account.
- **Free tier:** Yes - works with a free ChatGPT account (limited usage).
- **Paid:** Included with ChatGPT Plus $20/mo, Pro $200/mo, Business $25/user/mo, Enterprise/Edu custom; or pay-as-you-go via OpenAI API.

#### GitHub Copilot

- **Description:** The original mainstream AI pair programmer. Inline completions, Copilot Chat, agent mode, and PR review across VS Code, JetBrains, Neovim, Visual Studio, and Xcode. Now supports multi-model selection (GPT, Claude, Gemini).
- **URL:** https://github.com/features/copilot
- **VS Code integration:** First-class. Install the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) extensions, or run `code --install-extension GitHub.copilot GitHub.copilot-chat`. Sign in with your GitHub account.
- **Free tier:** Yes - Copilot Free (limited completions and chat messages/month).
- **Paid:** Pro $10/mo; Pro+ $39/mo; Business $19/user/mo; Enterprise $39/user/mo.

#### Google Antigravity

- **Description:** Google's new agent-first development platform (successor to the Windsurf/Gemini Code Assist vision). Provides an agent-centric IDE where Gemini models autonomously plan, edit, run, and verify code across the workspace and browser.
- **URL:** https://antigravity.google
- **Free tier:** Yes - generous free preview tier with Gemini access during early availability.
- **Paid:** Bundled with Google AI / Gemini Code Assist plans (Standard ~$19/user/mo, Enterprise ~$45/user/mo).

#### JetBrains AI Assistant + Junie

- **Description:** Native AI integration across all JetBrains IDEs (IntelliJ, PyCharm, WebStorm, Rider, etc.). Junie is the autonomous coding agent that can plan and execute multi-step tasks inside the IDE.
- **URL:** https://www.jetbrains.com/ai/
- **Free tier:** Yes - AI Free tier with limited credits and local-model support.
- **Paid:** AI Pro $10/mo; AI Ultimate $20/mo (bundled with All Products Pack options).

#### Zed

- **Description:** High-performance, multiplayer, Rust-built code editor with first-class AI agent panel, BYO-key support, and inline assistant. Strong for collaborative AI-assisted coding.
- **URL:** https://zed.dev
- **Free tier:** Yes - free to use; AI features available via BYO API keys or Zed Pro.
- **Paid:** Zed Pro $20/mo for hosted model access.


---

## CLI / Terminal Agents

#### Claude Code

- https://github.com/techjarves/ClaudeCode-Portable

- **Description:** Anthropic's official terminal-based agentic coding tool. Runs in your shell, reads/edits files, executes commands, and integrates with VS Code, JetBrains, and GitHub Actions. Excellent for long-horizon agentic work driven by Claude Sonnet/Opus.
- **URL:** https://www.anthropic.com/claude-code
- **VS Code integration:** CLI-first with a companion extension. Install the CLI via `npm install -g @anthropic-ai/claude-code`, then install the [Claude Code for VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) extension (or run `code --install-extension anthropic.claude-code`) for inline diffs and an integrated sidebar.
- **Free tier:** No standalone free tier; usage counts against Claude API credits or Claude Pro/Max subscription.
- **Paid:** Included with Claude Pro $20/mo or Claude Max $100-$200/mo; pay-as-you-go via Anthropic API.

#### OpenAI Codex CLI

- **Description:** OpenAI's open-source terminal coding agent (rewritten in Rust). Runs locally, executes commands in a sandbox, supports MCP servers, and pairs with the Codex cloud agent and the Codex IDE extension for VS Code/JetBrains/Cursor.
- **URL:** https://github.com/openai/codex
- **VS Code integration:** Install the [OpenAI Codex / ChatGPT](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) extension or run `code --install-extension openai.chatgpt`. Pairs with the `codex` CLI installed via `npm install -g @openai/codex`.
- **Free tier:** Tool is free and open source; requires OpenAI API key or ChatGPT plan.
- **Paid:** Included with ChatGPT Plus $20/mo, Pro $200/mo, Business $25/user/mo, or pay-per-token via OpenAI API.

#### Antigravity CLI (formerly Gemini CLI)

- **Description:** Google's new Go-built terminal AI agent and successor to Gemini CLI. Unified with the Antigravity 2.0 agent harness, supports asynchronous multi-agent workflows, Agent Skills, Hooks, Subagents, and Antigravity plugins. Consumer Gemini CLI stopped serving requests on June 18, 2026.
- **URL:** https://antigravity.google/download
- **GitHub:** https://github.com/google-antigravity/antigravity-cli
- **VS Code integration:** CLI runs in VS Code's terminal. Download and install from https://antigravity.google/download.
- **Free tier:** Yes - free plan available for individuals.
- **Paid:** Bundled with Google AI / Antigravity plans (Standard ~$19/user/mo, Enterprise ~$45/user/mo) or via Google Cloud project billing.

#### openclaude-improved
- **Description:** An improved version of the Claude CLI with better performance and features.
- **URL:** https://github.com/0xwilliamortiz/openclaude-improved
- **Free tier:** Yes - open source and free to use.
- **Paid:** None - open source and free to use.

#### pi.dev
- **Description:** A platform for building and running AI agents. Offers a range of tools and services to help developers create and deploy AI agents. Supports long-running goals through extensions such as `pi-goal`, `Pi-Agent-Goal`, and `@narumitw/pi-goal`.
- **URL:** https://pi.dev
- **Free tier:** Yes - open source and free to use.
- **Paid:** None - open source and free to use.
- **Models:** https://pi.dev/models

#### OMP
- **Description:** A coding agent with the IDE wired in. Originally built on Mario Zechner’s wonderful Pi, omp adds everything you’re missing. Runs in your terminal and supports multiple AI providers.
- **URL:** https://omp.sh/
- **Free tier:** Yes - open source and free to use.
- **Paid:** None - open source and free to use.

### Specialized / Complementary Tools

#### Tabnine

- **Description:** Enterprise-focused AI coding assistant with strong privacy guarantees, on-prem/air-gapped deployment options, and personalized models trained on private repos. Works in all major IDEs.
- **URL:** https://www.tabnine.com
- **VS Code integration:** Native extension. Install [Tabnine](https://marketplace.visualstudio.com/items?itemName=TabNine.tabnine-vscode) or run `code --install-extension TabNine.tabnine-vscode`.
- **Free tier:** Yes - Basic free plan with short completions.
- **Paid:** Dev $9/mo; Enterprise $39/user/mo.

#### Sourcegraph Cody / Amp

- **Description:** Sourcegraph's AI coding assistant (Cody) and new agentic tool (Amp) combine deep codebase search with multi-model AI chat, autocomplete, and agentic task execution across very large repos.
- **URL:** https://sourcegraph.com/cody  |  https://ampcode.com
- **VS Code integration:** Native extensions. Install [Cody](https://marketplace.visualstudio.com/items?itemName=sourcegraph.cody-ai) (`code --install-extension sourcegraph.cody-ai`) and/or [Amp](https://marketplace.visualstudio.com/items?itemName=sourcegraph.amp) (`code --install-extension sourcegraph.amp`).
- **Free tier:** Yes - Cody Free plan with limited autocompletions and chats.
- **Paid:** Cody Pro $9/mo; Enterprise Starter $19/user/mo; Amp usage-based pricing.

#### Cline (VS Code extension)

- **Description:** Open-source autonomous coding agent for VS Code that can plan, edit files, run terminal commands, and use the browser. BYO-key model access (Claude, GPT, Gemini, local).
- **URL:** https://cline.bot
- **VS Code integration:** Built specifically for VS Code. Install [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) or run `code --install-extension saoudrizwan.claude-dev`. Add your model API key in the extension's settings panel.
- **Free tier:** Yes - extension is free; pay only for the underlying model API.
- **Paid:** Optional Cline-hosted model routing (usage-based).

#### Roo Code (VS Code extension)

- **Description:** Cline fork that adds multi-agent modes (Architect, Code, Ask, Debug), custom modes, and stronger orchestration. Fully open source.
- **URL:** https://roocode.com
- **VS Code integration:** Built specifically for VS Code. Install [Roo Code](https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline) or run `code --install-extension RooVeterinaryInc.roo-cline`. Configure model providers in the side panel.
- **Free tier:** Yes - free and open source; BYO model API key.
- **Paid:** [roomote](https://roomote.dev/). Roomote runs your actual dev environment, verifies its work, reviews the code with a different model, and hands back PRs with live previews for you to approve.

#### Replit Agent

- **Description:** Replit's in-browser AI agent that builds, runs, and deploys full applications from natural language - ideal for prototyping and learning.
- **URL:** https://replit.com
- **VS Code integration:** Browser-based; not a native VS Code extension. Replit publishes a [Replit](https://marketplace.visualstudio.com/items?itemName=Replit.replit) extension for SSH connections to Replit workspaces.
- **Free tier:** Yes - Starter plan with limited Agent usage.
- **Paid:** Core $20/mo (includes monthly Agent credits); Teams $35/user/mo.

#### Warp (AI Terminal)

- **Description:** Modern Rust-built terminal with built-in AI agent, command suggestions, natural-language-to-shell, and workflow automation. Excellent companion to any of the AI coding agents above.
- **URL:** https://warp.dev
- **Free tier:** Yes - free plan with limited AI requests.
- **Paid:** Pro $18/mo; Turbo $50/mo; Teams $22/user/mo.

## Quick Comparison

| Category | Best Free Option | Best Paid Pick |
|---|---|---|
| Full AI IDE | Windsurf Free | Cursor Pro ($20/mo) |
| IDE plugin | Continue / Copilot Free | GitHub Copilot Pro ($10/mo) |
| Terminal agent | OpenCode / Gemini CLI | Claude Code (via Claude Max) |
| Enterprise/secure | Amazon Q Free | Tabnine Enterprise / Cody Enterprise |
| Autonomous delegation | - | Devin / Antigravity |

#### Notes

- Most CLI tools (Claude Code, Codex, OpenCode, Gemini CLI, Cline, Roo Code) are BYO-key - the tool itself is free or near-free, and the real cost is your underlying model API usage.
- For VS Code, multiple extensions can run side-by-side (e.g., Copilot + Cline + Continue) and be switched per task. Use `code --list-extensions` to see what's already installed.
- Pricing is listed for individual developers; team and enterprise tiers typically add SSO, audit logging, admin controls, and zero-data-retention guarantees.
- Always check the latest pricing pages - this space is moving fast and tiers change frequently.

---

### AI Assisted Development (Online Tools)

- https://lovable.dev/ - Idea to app in seconds via AI enabled workflow and web based IDE
- https://base44.com/
- https://leap.new/
- https://zoer.ai/
- https://app.emergent.sh/ - A great lesser known provider that creates great output
- https://v0.dev/ - Vercel's AI-powered web application generator
- [Copilot](https://github.com/features/copilot) - GitHub's AI pair programming tool
- https://www.magicpatterns.com/
- [Replit](https://replit.com) - AI-powered coding platform
- https://app.tempo.new/
- [Aider](https://aider.chat/) - AI pair programming in your terminal
- https://rork.com/ - handles native mobile app generation
- https://bolt.dev/
- https://www.polymet.ai/
- https://bubble.io/
- https://boltstarter.com/
- https://vibebuilders.ai/
- https://dynamous.ai/
- https://github.com/eyaltoledano/claude-task-master - see https://www.youtube.com/watch?v=IF1VuThI_50
- https://www.aibuilderclub.com/
- https://www.buildwithai.io/braindumper
- https://memex.tech/
- https://www.orchids.app/
- https://github.com/All-Hands-AI/OpenHands + https://openhands.daytona.io/
- [AnotherWrapper](https://anotherwrapper.com/) - Build your startupin hours with AI enabled workflow and Next.js templates
- [Bolt.new](https://bolt.new/) - Prompt, run, edit, and deploy full-stack web apps
- [Bubble](https://bubble.io) - Visual programming platform with AI features
- [Codellm](https://codellm.abacus.ai/) - AI Code Editor + Assistant that works with many coding focused LLMs
- [CodeWhisperer](https://aws.amazon.com/codewhisperer) - Amazon's AI code completion tool
- [Durable](https://durable.co) - AI website builder for service businesses
- [Framer](https://www.framer.com) - AI-powered website and app prototyping tool
- [Hostinger AI](https://www.hostinger.com/ai-website-builder) - AI-powered website builder integrated with hosting services
- [Qodo (aka Codium)](https://www.qodo.ai/) - AI coding assistant with amazing features via the Windsurf IDE (formerly known as Codium)
- [Refraction](https://refraction.dev) - AI-powered code refactoring tool
- [Softr](https://www.softr.io/) - Build custom apps for your business, fast
- [Tabnine](https://www.tabnine.com) - AI code completion tool
- [Thunkable](https://thunkable.com) - Visual app builder with AI integration
- [Phind](https://www.phind.com/search?home=true) - From idea to code in record time
- [Code Snippets AI](https://codesnippets.ai/) - Revolutionize your coding workflow
- [Workik AI](https://workik.com/) - Code smarter with context-aware assistance

---

## Additional Tools to Consider

Below are research notes on popular AI coding tools not yet evaluated as full sections above.

#### Amazon Q Developer

- **Description:** AWS's AI-powered coding assistant (successor to CodeWhisperer). Adds code completions, conversational AI, security scanning, and deep AWS expertise to IDEs and the CLI.
- **URL:** https://aws.amazon.com/q/developer/
- **Free tier:** Yes - 1,000 LOC/month per user.
- **Paid:** Pro $19/user/mo.

#### Augment Code

- **Description:** Agentic software-development platform with a Context Engine that maps codebases by structure rather than keyword. Available via IDE extensions, the Auggie CLI, and a macOS orchestration workspace.
- **URL:** https://www.augmentcode.com
- **Free tier:** Trial with 30,000 credits.
- **Paid:** Indie $20/mo; Standard $60/mo/dev; Max $200/mo/dev; Enterprise custom.

#### Qwen Code

- **Description:** Open-source terminal AI coding agent optimized for Qwen models. Supports custom workflows, cron tasks, subagents, and multi-platform access.
- **URL:** https://qwen.ai/qwencode
- **GitHub:** https://github.com/QwenLM/qwen-code
- **Free tier:** Yes - free and open source.
- **Paid:** None (BYO API key).

#### Devin (Cognition cloud)

- **Description:** Cloud-based AI software engineer by Cognition. Autonomous task delegation, planning, coding, and PR review. Separate from the Devin Desktop IDE.
- **URL:** https://devin.ai
- **Free tier:** Yes - limited agent quota.
- **Paid:** Pro $20/mo; Max $200/mo; Teams; Enterprise custom.

#### Kilo Code

- **Description:** Open-source AI coding agent for VS Code, JetBrains, and the CLI. Supports 500+ models, switch models mid-task, and pay model providers at cost with zero markup.
- **URL:** https://kilo.ai
- **GitHub:** https://github.com/kilo-org/kilocode
- **Free tier:** Yes - free and open source.
- **Paid:** Pay-as-you-go hosted inference; Kilo Pass optional.

#### Pieces

- **Description:** AI-powered workflow context tool and snippet manager. Captures code, links, notes, and screenshots across the OS with on-device long-term memory and a Pieces Copilot.
- **URL:** https://pieces.app
- **Free tier:** Yes - full on-device AI, long-term memory, and IDE integrations.
- **Paid:** Pro $18.99/mo for premium LLMs and extended memory.

#### CodeRabbit

- **Description:** AI code review agent for GitHub, GitLab, and Azure DevOps. Auto-reviews PRs, generates summaries, and includes an Issue Planner.
- **URL:** https://www.coderabbit.ai
- **Free tier:** Yes - for open-source public repos.
- **Paid:** ~$24/mo/seat or $0.50/agent minute.

#### Sourcery

- **Description:** AI code review and real-time refactoring assistant for Python, JavaScript, and TypeScript. Reviews PRs and suggests clean-code improvements in the IDE.
- **URL:** https://sourcery.ai
- **Free tier:** Yes - for open-source projects.
- **Paid:** Pro $10/mo; Team $30/mo.

#### Blackbox AI

- **Description:** Multi-agent coding platform with Chairman LLM arbitration (dispatches tasks to multiple agents and picks the best result). Includes a proprietary IDE, VS Code extension, CLI, cloud, API, and mobile apps.
- **URL:** https://www.blackbox.ai
- **Free tier:** Yes - basic tier.
- **Paid:** Pro $10/mo; Pro Plus $20/mo; Pro Max $40/mo; Enterprise custom.

#### Aider

- **Description:** Terminal-based AI pair programming tool. Works with your local git repo, supports multiple models, and can edit files in place with automatic commits.
- **URL:** https://aider.chat/
- **GitHub:** https://github.com/paul-gauthier/aider
- **Free tier:** Yes - free and open source.
- **Paid:** None (BYO API key).

