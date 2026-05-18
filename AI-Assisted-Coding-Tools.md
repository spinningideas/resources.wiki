## AI Assisted Development

Below are an ever changing list of tools that are AI Assisted Development Tools (ordered roughly by quality with "best" at top)

### AI Assisted Development IDE (Installable IDEs)

# AI-Assisted Development Tools

A curated list of top IDE and CLI tools for AI-assisted software development. Pricing reflects publicly listed individual/pro tiers as of 2025-2026 and can change; always verify on the vendor site.

## IDE-Based / Editor Tools

### 1. Cursor

- **Description:** AI-first code editor (VS Code fork) with deep agent mode, multi-file edits, codebase indexing, and tab-completion powered by frontier models (Claude, GPT, Gemini). Industry-leading agentic coding experience inside an editor.
- **URL:** https://cursor.com
- **Free tier:** Yes - Hobby plan with limited slow requests and 2 weeks Pro trial.
- **Paid:** Pro ~$20/mo; Business ~$40/user/mo; Ultra ~$200/mo.

### 2. GitHub Copilot

- **Description:** The original mainstream AI pair programmer. Inline completions, Copilot Chat, agent mode, and PR review across VS Code, JetBrains, Neovim, Visual Studio, and Xcode. Now supports multi-model selection (GPT, Claude, Gemini).
- **URL:** https://github.com/features/copilot
- **VS Code integration:** First-class. Install the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) extensions, or run `code --install-extension GitHub.copilot GitHub.copilot-chat`. Sign in with your GitHub account.
- **Free tier:** Yes - Copilot Free (limited completions and chat messages/month).
- **Paid:** Pro $10/mo; Pro+ $39/mo; Business $19/user/mo; Enterprise $39/user/mo.

### 3. Google Antigravity

- **Description:** Google's new agent-first development platform (successor to the Windsurf/Gemini Code Assist vision). Provides an agent-centric IDE where Gemini models autonomously plan, edit, run, and verify code across the workspace and browser.
- **URL:** https://antigravity.google
- **Free tier:** Yes - generous free preview tier with Gemini access during early availability.
- **Paid:** Bundled with Google AI / Gemini Code Assist plans (Standard ~$19/user/mo, Enterprise ~$45/user/mo).

### 4. Windsurf (formerly Codeium)

- **Description:** Agentic IDE (VS Code fork) by the Windsurf team featuring "Cascade" multi-step agent, Supercomplete, and deep context awareness. Now part of Cognition (Devin).
- **URL:** https://windsurf.com
- **Free tier:** Yes - free plan with limited credits.
- **Paid:** Pro $15/mo; Teams $30/user/mo; Enterprise custom.

### 5. JetBrains AI Assistant + Junie

- **Description:** Native AI integration across all JetBrains IDEs (IntelliJ, PyCharm, WebStorm, Rider, etc.). Junie is the autonomous coding agent that can plan and execute multi-step tasks inside the IDE.
- **URL:** https://www.jetbrains.com/ai/
- **Free tier:** Yes - AI Free tier with limited credits and local-model support.
- **Paid:** AI Pro $10/mo; AI Ultimate $20/mo (bundled with All Products Pack options).

### 6. Zed

- **Description:** High-performance, multiplayer, Rust-built code editor with first-class AI agent panel, BYO-key support, and inline assistant. Strong for collaborative AI-assisted coding.
- **URL:** https://zed.dev
- **Free tier:** Yes - free to use; AI features available via BYO API keys or Zed Pro.
- **Paid:** Zed Pro $20/mo for hosted model access.

### 7. Continue

- **Description:** Open-source AI code assistant extension for VS Code and JetBrains. Plug in any model (OpenAI, Anthropic, local Ollama, etc.) with full customization of rules, context providers, and slash commands.
- **URL:** https://continue.dev
- **VS Code integration:** Native extension. Install [Continue](https://marketplace.visualstudio.com/items?itemName=Continue.continue) from the Marketplace, or run `code --install-extension Continue.continue`. Configure providers/models in `config.yaml`.
- **Free tier:** Yes - fully free and open source (you pay only for the underlying model API).
- **Paid:** Continue Hub Teams/Enterprise plans for shared assistants (custom pricing).

## CLI / Terminal Agents

### 8. Claude Code

- **Description:** Anthropic's official terminal-based agentic coding tool. Runs in your shell, reads/edits files, executes commands, and integrates with VS Code, JetBrains, and GitHub Actions. Excellent for long-horizon agentic work driven by Claude Sonnet/Opus.
- **URL:** https://www.anthropic.com/claude-code
- **VS Code integration:** CLI-first with a companion extension. Install the CLI via `npm install -g @anthropic-ai/claude-code`, then install the [Claude Code for VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) extension (or run `code --install-extension anthropic.claude-code`) for inline diffs and an integrated sidebar.
- **Free tier:** No standalone free tier; usage counts against Claude API credits or Claude Pro/Max subscription.
- **Paid:** Included with Claude Pro $20/mo or Claude Max $100-$200/mo; pay-as-you-go via Anthropic API.

### 9. OpenAI Codex CLI

- **Description:** OpenAI's open-source terminal coding agent (rewritten in Rust). Runs locally, executes commands in a sandbox, supports MCP servers, and pairs with the Codex cloud agent and the Codex IDE extension for VS Code/JetBrains/Cursor.
- **URL:** https://github.com/openai/codex
- **VS Code integration:** Install the [OpenAI Codex / ChatGPT](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt) extension or run `code --install-extension openai.chatgpt`. Pairs with the `codex` CLI installed via `npm install -g @openai/codex`.
- **Free tier:** Tool is free and open source; requires OpenAI API key or ChatGPT plan.
- **Paid:** Included with ChatGPT Plus $20/mo, Pro $200/mo, Business $25/user/mo, or pay-per-token via OpenAI API.

### 10. OpenCode

- **Description:** Open-source, provider-agnostic terminal-native AI coding agent (TUI). Works with Anthropic, OpenAI, Google, local models via Ollama, and many others. Great alternative to Claude Code / Codex CLI for those who want full model choice.
- **URL:** https://opencode.ai
- **Free tier:** Yes - tool is free and open source; pay only for the underlying model API.
- **VS Code integration:** Runs in VS Code's integrated terminal - install the CLI via `npm install -g opencode-ai` or `curl -fsSL https://opencode.ai/install | bash`. No dedicated extension; use VS Code's terminal panel alongside the editor.
- **Paid:** Optional OpenCode Zen managed inference; otherwise BYO-key.

### 11. Gemini CLI

- **Description:** Google's open-source terminal AI agent powered by Gemini. Supports tool use, MCP, large 1M-token context, file edits, and shell execution. Strong free quota for individuals via personal Google account.
- **URL:** https://github.com/google-gemini/gemini-cli
- **VS Code integration:** CLI runs in VS Code's terminal (`npm install -g @google/gemini-cli`). For a native experience, install the [Gemini Code Assist](https://marketplace.visualstudio.com/items?itemName=Google.geminicodeassist) extension or run `code --install-extension Google.geminicodeassist`.
- **Free tier:** Yes - generous free quota (60 requests/min, 1,000/day) with a personal Google account.
- **Paid:** Higher limits via Gemini Code Assist Standard ~$19/user/mo or Vertex AI pay-as-you-go.

## Specialized / Complementary Tools

### 12. Tabnine

- **Description:** Enterprise-focused AI coding assistant with strong privacy guarantees, on-prem/air-gapped deployment options, and personalized models trained on private repos. Works in all major IDEs.
- **URL:** https://www.tabnine.com
- **VS Code integration:** Native extension. Install [Tabnine](https://marketplace.visualstudio.com/items?itemName=TabNine.tabnine-vscode) or run `code --install-extension TabNine.tabnine-vscode`.
- **Free tier:** Yes - Basic free plan with short completions.
- **Paid:** Dev $9/mo; Enterprise $39/user/mo.

### 13. Sourcegraph Cody / Amp

- **Description:** Sourcegraph's AI coding assistant (Cody) and new agentic tool (Amp) combine deep codebase search with multi-model AI chat, autocomplete, and agentic task execution across very large repos.
- **URL:** https://sourcegraph.com/cody  |  https://ampcode.com
- **VS Code integration:** Native extensions. Install [Cody](https://marketplace.visualstudio.com/items?itemName=sourcegraph.cody-ai) (`code --install-extension sourcegraph.cody-ai`) and/or [Amp](https://marketplace.visualstudio.com/items?itemName=sourcegraph.amp) (`code --install-extension sourcegraph.amp`).
- **Free tier:** Yes - Cody Free plan with limited autocompletions and chats.
- **Paid:** Cody Pro $9/mo; Enterprise Starter $19/user/mo; Amp usage-based pricing.

### 14. Amazon Q Developer (formerly CodeWhisperer)

- **Description:** AWS's AI coding assistant with deep AWS integration, agentic workflows, security scanning, and code transformation (e.g., Java upgrades). Available in VS Code, JetBrains, Visual Studio, AWS Console, and CLI.
- **URL:** https://aws.amazon.com/q/developer/
- **VS Code integration:** Native extension. Install [Amazon Q](https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.amazon-q-vscode) or run `code --install-extension AmazonWebServices.amazon-q-vscode`. Sign in with AWS Builder ID or IAM Identity Center.
- **Free tier:** Yes - generous Free tier including 50 chat messages/mo and limited agent invocations.
- **Paid:** Q Developer Pro $19/user/mo.

### 15. Cline (VS Code extension)

- **Description:** Open-source autonomous coding agent for VS Code that can plan, edit files, run terminal commands, and use the browser. BYO-key model access (Claude, GPT, Gemini, local).
- **URL:** https://cline.bot
- **VS Code integration:** Built specifically for VS Code. Install [Cline](https://marketplace.visualstudio.com/items?itemName=saoudrizwan.claude-dev) or run `code --install-extension saoudrizwan.claude-dev`. Add your model API key in the extension's settings panel.
- **Free tier:** Yes - extension is free; pay only for the underlying model API.
- **Paid:** Optional Cline-hosted model routing (usage-based).

### 16. Roo Code (VS Code extension)

- **Description:** Cline fork that adds multi-agent modes (Architect, Code, Ask, Debug), custom modes, and stronger orchestration. Fully open source.
- **URL:** https://roocode.com
- **VS Code integration:** Built specifically for VS Code. Install [Roo Code](https://marketplace.visualstudio.com/items?itemName=RooVeterinaryInc.roo-cline) or run `code --install-extension RooVeterinaryInc.roo-cline`. Configure model providers in the side panel.
- **Free tier:** Yes - free and open source; BYO model API key.
- **Paid:** None.

### 17. Replit Agent

- **Description:** Replit's in-browser AI agent that builds, runs, and deploys full applications from natural language - ideal for prototyping and learning.
- **URL:** https://replit.com
- **VS Code integration:** Browser-based; not a native VS Code extension. Replit publishes a [Replit](https://marketplace.visualstudio.com/items?itemName=Replit.replit) extension for SSH connections to Replit workspaces.
- **Free tier:** Yes - Starter plan with limited Agent usage.
- **Paid:** Core $20/mo (includes monthly Agent credits); Teams $35/user/mo.

### 18. Devin (Cognition)

- **Description:** Fully autonomous software engineering agent that can plan, code, test, and ship work over long horizons via web dashboard, Slack, and IDE integrations. Best suited for delegating complete tasks.
- **URL:** https://devin.ai
- **VS Code integration:** No dedicated extension - Devin runs as a remote agent accessed via web dashboard, Slack, Linear, and GitHub. Review its changes via PRs in VS Code.
- **Free tier:** No - usage-based ACU credits only.
- **Paid:** Core $20/mo (limited ACUs); Team $500/mo (250 ACUs) and Enterprise tiers.

### 19. Warp (AI Terminal)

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

### AI Assisted Development (Online Tools) BEST

- https://lovable.dev/ - Idea to app in seconds via AI enabled workflow and web based IDE
- https://base44.com/
- https://leap.new/
- https://zoer.ai/
- https://app.emergent.sh/ - A great lesser known provider that creates great output
- https://www.anthropic.com/claude-code
- https://v0.dev/ - Vercel's AI-powered web application generator
- [Copilot](https://github.com/features/copilot) - GitHub's AI pair programming tool
- [Cursor](https://www.cursor.com/) - Cursor is a fork of VSCode with AI code generation and code editor
- https://www.magicpatterns.com/
- [Replit](https://replit.com) - AI-powered coding platform
- [Cline](https://github.com/cline/cline) - VS Code extension that works with many coding focused LLMs
- [Roo Cline 3.0](https://roocline.com) - Build AI Apps with AI using this VScode extension Cline fork
- [windsurf](https://windsurf.com//) - Elevate your code with intelligent testing

### AI Assisted Development (Online Tools)  GOOD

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
- [tabnine](https://www.tabnine.com/) - Supercharge your coding workflow
- [Phind](https://www.phind.com/search?home=true) - From idea to code in record time
- [Code Snippets AI](https://codesnippets.ai/) - Revolutionize your coding workflow
- [Workik AI](https://workik.com/) - Code smarter with context-aware assistance

