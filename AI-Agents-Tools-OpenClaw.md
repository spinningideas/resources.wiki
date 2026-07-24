# AI Agents - OpenClaw

A curated survey of solutions for having a **Continuously** (aka AFK or "Away From Keyboard") running AI agent (and tools from the "OpenClaw" ecosystem and adjacent projects). 

Each entry covers how the solution works, how to get started, and a balanced assessment of pros and cons drawn from READMEs and community sources (Reddit, GitHub discussions, authoritative blogs). The list spans the full spectrum - from sub-1MB Zig binaries to full desktop GUI apps - and includes lightweight runtimes, multi-agent orchestrators, database-native agents, skill registries, and security tooling.

The AI world moves fast, and OpenClaw's alternatives exist (security researchers' words: shell access + plaintext API keys + unrestricted local exec) has quietly pushed a lot of developers to start looking around.

As part of evaluating OpenClaw alternatives for the past few weeks here's what I found:

---

# OpenClaw

- REPO: https://github.com/openclaw/openclaw
- README: https://github.com/openclaw/openclaw/blob/main/README.md
- Website: https://openclaw.ai/
- Docs: https://docs.openclaw.ai/
- Description: OpenClaw is the original personal AI assistant you run on your own devices - the project that inspired the entire "claw" ecosystem. It answers on the channels you already use (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, WebChat, and more), runs browser control, executes shell commands, and extends via a skills platform. Any OS. Any platform. The lobster way. 🦞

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

OpenClaw is a Node.js (TypeScript) runtime built around a local-first Gateway - a WebSocket control plane that runs on your machine at `ws://127.0.0.1:18789`. The Gateway manages sessions, channels, tools, cron jobs, webhooks, and the Control UI. All inbound messages from connected chat channels (WhatsApp via Baileys, Telegram via grammY, Slack via Bolt, Discord via discord.js, Google Chat, Signal via signal-cli, BlueBubbles/iMessage, Microsoft Teams, Matrix, Zalo, WebChat) flow into the Gateway, which routes them to the Pi agent runtime running in RPC mode. The agent uses your chosen LLM (Anthropic Claude, OpenAI, or any OpenAI-compatible provider) to reason and respond, with tool streaming and block streaming. Key subsystems include:

- **Browser control** - dedicated openclaw-managed Chrome/Chromium with CDP control for web browsing, form filling, and data extraction.
- **Canvas + A2UI** - agent-driven visual workspace rendered on macOS/iOS/Android.
- **Voice Wake + Talk Mode** - always-on speech with ElevenLabs TTS for macOS/iOS/Android.
- **Nodes** - companion apps on macOS (menu bar), iOS, and Android that expose camera, screen recording, location, and notifications to the agent.
- **Skills platform** - bundled, managed, and workspace skills installed from ClawHub or written locally as `SKILL.md` files.
- **Multi-agent routing** - route inbound channels/accounts/peers to isolated agents with separate workspaces and session histories.
- **Security sandbox** - per-session Docker sandboxes for group/channel sessions; DM pairing by default (unknown senders get a pairing code).
- **Remote access** - Tailscale Serve/Funnel or SSH tunnels; Gateway stays bound to loopback.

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

- The original and most feature-complete personal AI assistant in the ecosystem - all other "claw" projects are forks, reimplementations, or extensions of this codebase.
- Widest channel coverage of any project: WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, BlueBubbles (iMessage), Microsoft Teams, Matrix, Zalo, Zalo Personal, WebChat - 13+ channels.
- Full system access (bash, file read/write, browser control, cron, webhooks, Gmail Pub/Sub) makes it a genuine "Do-AI" rather than a chatbot.
- Companion native apps for macOS (menu bar), iOS, and Android with Voice Wake, Talk Mode, Canvas, camera, and screen recording.
- Skills platform with ClawHub registry - install community skills or write your own `SKILL.md` files; agent can even write its own skills.
- Multi-agent routing: isolate different channels/accounts to separate agent workspaces with independent session histories.
- 695 contributors, 48 releases, MIT license - the most active and battle-tested project in the ecosystem.
- Tailscale Serve/Funnel integration for secure remote access without opening router ports.
- Model failover and auth profile rotation - switch between Anthropic/OpenAI/local models with automatic fallback.
- Recommended model: Anthropic Claude Opus 4.6 via Pro/Max subscription (no per-token API cost).

## Cons

- Node.js/TypeScript stack: higher RAM footprint (~50-200MB) and slower startup than Go/Rust/Zig alternatives (PicoClaw, ZeroClaw, NullClaw).
- Requires Node.js >= 22 - older systems need a Node upgrade before install.
- Windows requires WSL2; native Windows install is not supported.
- Full system access (bash, file write, shell execution) is powerful but dangerous - requires careful SOUL.md configuration and sandbox setup for group/channel sessions.
- Known CVEs and security incidents (CVE-2026-25253, ClawHavoc malicious skills, ~42,000 exposed instances reported) - security hardening is the user's responsibility.
- WhatsApp integration uses Baileys (unofficial WhatsApp Web reverse-engineering library) - fragile and may break with WhatsApp updates or violate WhatsApp ToS.
- Skill quality on ClawHub varies; the ClawHavoc incident (341 malicious skills, 9,000+ compromised installations) shows the risks of community skill registries.
- Complex configuration surface (`openclaw.json` with many keys) - the wizard helps but advanced setups require reading the full docs.
- No built-in billing or usage caps - API costs can accumulate if the agent is left running with expensive models.

---

---

## Comparison Table

| # | Name | Language | Type | Description |
| - | ---- | -------- | ---- | ----------- |
| [1](#openclaw) | openclaw | Node.js / TypeScript | Personal AI assistant | The original OpenClaw - local-first Gateway, 13+ channels, browser control, skills platform. Any OS. 🦞 |
| [2](#zeroclaw) | zeroclaw | Rust | Lightweight runtime | Swappable trait-based AI assistant; secure by design |
| [3](#nanobot) | nanobot (NanoClaw) | Python | Lightweight runtime | 4,000-line OpenClaw reimplementation from HKU research lab |
| [4](#trustclaw) | TrustClaw | Cloud / Unknown | Managed cloud agent | Cloud-based managed AI agent focused on security, providing an alternative to running potentially vulnerable local agents |
| [5](#moltworker) | Moltworker | TypeScript | Cloudflare Serverless | Open-source middleware solution to run the OpenClaw agent entirely on Cloudflare's serverless edge |

---

## Quick notes:

- ZeroClaw and NanoClaw are the most direct OpenClaw replacements if you want self-hosted

- TrustClaw is the move if you want it managed

- Nanobot has the broadest platform support out of the box


- Moltworker is the move if you know Cloudflare and want cloud-hosted but self-controlled

---

## Hosted Options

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

---

## Other Directories

- https://github.com/sameeerkashyap/awesome-claw

---

## Setup Tips/Tools

- https://github.com/Gen-Verse/OpenClaw-RL

---

# Deployment/Hosting Options

A survey of the most practical ways to host OpenClaw-family agents (OpenClaw, nanobot, PicoClaw, ZeroClaw, etc.) - from zero-config cloud platforms to always-on home hardware. Each option covers how it works, how to get started, estimated cost, and honest pros/cons.

---

- https://github.com/bfzli/clawhost

## Railway (Cloud PaaS - Easiest)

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
- Free tier available but sleeps on inactivity - Hobby plan required for always-on 24/7 operation.

### Pros

- Zero terminal or server management - entire setup is browser-based; no command line needed.
- Public HTTPS URL out of the box; accessible from phone via browser or messaging apps.
- Multiple instances supported (deploy template again for a separate personal/work agent).
- Backups are portable: export from `/setup`, download `.tar.gz`, re-import anywhere (VPS, Docker, home server).
- Active Railway community and good uptime SLA.

### Cons

- No terminal access inside the container - advanced config requires environment variables only.
- Free tier sleeps on inactivity; Hobby plan required for always-on 24/7 operation.
- Data lives on Railway's infrastructure - less privacy than self-hosting.
- One AI provider active at a time (can switch via setup wizard re-run).
- Railway pricing can change; no long-term cost guarantee.

---

## Hostinger VPS (Cloud VPS - Best Value for Full Control)

**Best for:** Users who want a dedicated Linux server with root access at low cost, without managing physical hardware.

### How it works

Hostinger offers OpenClaw-specific VPS plans with a one-click Docker template that pre-installs OpenClaw (via Docker Compose) on an Ubuntu VPS. After provisioning, you complete onboarding via the VPS terminal (SSH or Hostinger's browser terminal) and access the dashboard at the server's public IP. The VPS is a dedicated Linux environment - you have full root access, can install additional tools, and the agent runs persistently as a Docker service. Hostinger also supports a WordPress integration skill for content automation.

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

- **KVM 2 plan:** ~$5–8/month (2 vCPU, 8GB RAM, 100GB NVMe) - more than enough for OpenClaw.
- **AI API costs:** separate (Claude, OpenAI, Gemini).
- No sleep/idle limits - VPS runs 24/7 for the flat monthly fee.

### Pros

- Full root Linux access - install any tools, run multiple agents, customize freely.
- One-click OpenClaw Docker template removes manual installation friction.
- Flat monthly cost with no per-request charges; predictable billing.
- VPS isolates the agent from your personal desktop - better security posture than running locally.
- Hostinger's hPanel makes DNS, firewall, and SSL management accessible to non-sysadmins.
- Good global data center coverage; low latency for most regions.

### Cons

- Requires basic Linux/SSH comfort - not as zero-config as Railway.
- Hostinger support pages are not publicly crawlable; documentation must be accessed via their portal directly.
- No built-in auto-scaling - if agent workload spikes, you must manually upgrade the plan.
- VPS data is on Hostinger's infrastructure; review their data residency policies for sensitive use cases.
- OpenClaw's known security issues (CVEs, exposed gateway ports) require manual hardening - bind gateway to `127.0.0.1` and use a reverse proxy (nginx/Caddy) with HTTPS.

### Key Links

- [Hostinger OpenClaw VPS Hosting (1-Click Setup)](https://www.hostinger.com/vps/openclaw-hosting)
- [Hostinger VPS Docker/OpenClaw page](https://www.hostinger.com/vps/docker/openclaw)
- [How to Install OpenClaw on Hostinger VPS (Template)](https://www.hostinger.com/support/how-to-install-openclaw-on-hostinger-vps-template-installation/)
- [How to Install OpenClaw on Hostinger VPS (Manual)](https://www.hostinger.com/support/how-to-install-openclaw-on-hostinger-vps/)
- [How to connect OpenClaw to WordPress using Hostinger VPS](https://www.hostinger.com/support/how-to-connect-openclaw-to-wordpress-using-hostinger-vps/)
- [Reddit: Has anyone tried running OpenClaw on Hostinger?](https://www.reddit.com/r/Hostinger/comments/1r3j1wf/has_anyone_here_tried_running_openclaw_on_a/)

---

## AWS with Amazon Bedrock (Cloud - Enterprise / Production)

**Best for:** Teams or power users who want enterprise-grade security, compliance, multi-model flexibility, and no external API key management.

### How it works

The [aws-samples/sample-OpenClaw-on-AWS-with-Bedrock](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock) project provides a CloudFormation template that deploys OpenClaw on AWS using Amazon Bedrock as the unified LLM API - eliminating the need to manage Anthropic/OpenAI/Google API keys directly. Two deployment modes are available:

- **Serverless (AgentCore Runtime):** Recommended for production. Agents execute on-demand; pay only when running. Typical cost $15–30/month vs $50/month for always-on EC2 - 40–70% savings for typical usage.
- **Standard (EC2):** OpenClaw runs on a dedicated EC2 instance (Graviton ARM for best price/performance, or EC2 Mac for Apple Silicon workflows). Predictable fixed cost, full control, 24/7 availability.

CloudFormation automates VPC, subnets, security groups, EC2 provisioning, Node.js/Docker install, Bedrock integration, and gateway token generation. Access is via SSM Session Manager (no public ports exposed). An alternative Kiro AI-guided deployment lets you deploy by chatting with an AI assistant instead of running commands.

### Getting Started

1. Prerequisites: AWS account with Bedrock access, AWS CLI + SSM Session Manager Plugin installed, EC2 key pair created in target region.
2. Enable Bedrock models in the [Bedrock Console](https://console.aws.amazon.com/bedrock/) for your region.
3. **One-click deploy (recommended - ~8 min):** Click the **Launch Stack** button in the [README](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock) → select your EC2 key pair → deploy → check **CloudFormation Outputs** tab for the ready-to-use URL.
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

- IAM roles eliminate API key risks - no Anthropic/OpenAI keys stored in config files.
- CloudTrail logs every API call; VPC Endpoints keep traffic private - enterprise compliance-ready.
- Multi-model support: switch between Claude 4.6, Nova, DeepSeek via Bedrock without reconfiguring.
- SSM Session Manager access means no public ports exposed - strongest network security posture of any option.
- Works in 30+ AWS regions via Global CRIS profiles.
- EC2 Mac option supports Apple Silicon workflows (iOS/macOS development teams).
- 8 contributors, actively maintained by AWS Samples.

### Cons

- Most complex setup of all options - requires AWS account, CLI tools, IAM knowledge, and Bedrock model enablement.
- Cost is higher than Railway or Hostinger for simple personal use (~$55–80/month total vs $10–15/month).
- Bedrock model availability varies by region; must enable models manually before deployment.
- EC2 Mac instances have a 24-hour minimum allocation - expensive for testing.
- CloudFormation stack teardown required to fully clean up resources (easy to forget and incur charges).
- SSM port forwarding session must be kept open to access the Web UI - not as convenient as a public URL.

### Key Links

- [GitHub: aws-samples/sample-OpenClaw-on-AWS-with-Bedrock](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock)
- [Deployment Guide (DEPLOYMENT.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/DEPLOYMENT.md)
- [AgentCore Serverless Deployment (README_AGENTCORE.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/README_AGENTCORE.md)
- [Kiro AI-Guided Deployment (QUICK_START_KIRO.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/QUICK_START_KIRO.md)
- [Security Details (SECURITY.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/SECURITY.md)
- [Troubleshooting (TROUBLESHOOTING.md)](https://github.com/aws-samples/sample-OpenClaw-on-AWS-with-Bedrock/blob/main/TROUBLESHOOTING.md)
- [Complete OpenClaw on AWS Setup Guide (Substack)](https://sidsaladi.substack.com/p/how-to-set-up-openclaw-the-complete)

---

## Mac Mini (Self-Hosted - Best Home Server Option)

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
- **Electricity:** ~6–12W idle = ~$5–10/year at average US rates - essentially free to run.
- **AI API costs:** Claude/OpenAI as usual, or $0 with local Ollama/MLX models.
- **Break-even vs cloud:** Pays for itself vs a $10/month VPS in ~3–4 years; vs $50/month AWS in ~1 year.

### Pros

- Silent, ultra-low-power (6–12W idle) - can run 24/7 on a desk without noise or meaningful electricity cost.
- Full macOS environment: native Node.js, no WSL2 friction, launchd for reliable auto-start on boot.
- Apple Silicon (M2/M4) unified memory enables local LLM inference via Ollama or MLX - run agents with zero API costs and full privacy.
- All data stays on your hardware - strongest privacy posture of any option.
- Can run 8+ specialized agents simultaneously on a single M4 Mini (community validated on Reddit).
- Deep Apple ecosystem integration: iMessage, Calendar, Reminders, Shortcuts accessible to agents.
- One-time hardware cost; no recurring hosting fees.

### Cons

- Upfront hardware cost ($350–800) vs $5–10/month cloud.
- Requires home network to stay up - power outages, ISP downtime, or router issues kill the agent.
- Remote access requires a tunnel (Tailscale/Cloudflare) or port forwarding - adds setup complexity.
- Running large local LLMs requires 16GB+ RAM (M4 Pro/Max for serious inference); base M2/M4 8GB is limited to smaller models.
- No managed backups - you must set up Time Machine or rsync yourself.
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

OpenClaw does not support native Windows installation - it relies on Linux system services (POSIX process management, Unix sockets, WhatsApp Web protocol). The official solution is **WSL2 (Windows Subsystem for Linux)** with Ubuntu, which provides a full Linux kernel running inside Windows with near-native performance. The OpenClaw CLI and gateway run entirely inside the WSL2 Ubuntu environment. The Web UI is accessible from Windows browsers at `http://localhost:18789` (with a portproxy rule if localhost forwarding fails). A Windows Task Scheduler entry auto-starts the WSL2 gateway service on Windows login.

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
8. Performance tip: store all OpenClaw files inside the WSL2 filesystem (`/home/username/`), not on `/mnt/c/` - cross-filesystem access is 10–20x slower.
9. Limit WSL2 resource usage by creating `C:\Users\YourName\.wslconfig`:
   ```
   [wsl2]
   memory=4GB
   processors=2
   swap=2GB
   ```

### Cost

- **Hardware:** Uses your existing Windows PC - no additional hardware cost.
- **Electricity:** A desktop PC draws 50–150W idle vs 6–12W for a Mac Mini - meaningfully higher if running 24/7.
- **AI API costs:** Claude/OpenAI/Gemini as usual.

### Pros

- Uses hardware you already own - zero additional hardware cost.
- WSL2 provides a genuine Linux environment with near-native performance; most Linux guides apply directly.
- Full control over data, no cloud dependency, no recurring hosting fees.
- Windows Task Scheduler + systemd combination gives reliable auto-start on boot.
- Can run Ollama for local LLM inference on Windows GPU (NVIDIA CUDA supported in WSL2).
- Windows Defender exclusions and `.wslconfig` resource caps give reasonable control over system impact.

### Cons

- WSL2 is required - native Windows install is not supported; adds setup friction vs macOS or Linux.
- WSL2 IP changes on restart, requiring portproxy rules to be refreshed (automate via Task Scheduler).
- Gateway won't auto-start after reboot without explicit Task Scheduler setup - easy to miss.
- WhatsApp QR code rendering can fail in Windows terminals; requires `--use-web-qr` flag or terminal font adjustment.
- High idle power draw if running 24/7 on a desktop PC (50–150W) vs Mac Mini (6–12W) or cloud VPS.
- Windows Defender can flag WSL2 processes; requires exclusions to avoid performance degradation.
- Security hardening is manual - bind gateway to `127.0.0.1`, use strong auth tokens, update regularly to patch CVEs.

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

---

# Use Cases

- https://github.com/hesamsheikh/awesome-openclaw-usecases
- [Matthew Berman Use Case Prompts](https://gist.github.com/mberman84/63163d6839053fbf15091238e5ada5c2) + [SOUL.md](https://gist.github.com/mberman84/cd6924c7058ba5251a773dac177ae756) + [IDENTITY.md](https://gist.github.com/mberman84/a128371ffb1fc28554f515905a8bddcd) + [PRD.md](https://gist.github.com/mberman84/5ccf2085d0049581b4675f7fe64e9b87)

---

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

---

# Operations/Runbooks

- [openclaw-runbook](https://github.com/digitalknk/openclaw-runbook)
- [peteromallet/dataclaw](https://github.com/peteromallet/dataclaw)

---

# Additional Sources

- https://www.reddit.com/r/clawdbot/comments/1r6xqaq/top_openclaw_alternatives_worth_actually_trying/

---

# Alternatives

## ZeroClaw

- REPO: https://github.com/zeroclaw-labs/zeroclaw
- README: https://github.com/zeroclaw-labs/zeroclaw/blob/main/README.md
- Description: Fast, small, and fully autonomous AI assistant infrastructure - deploy anywhere, swap anything. Zero overhead, zero compromise, 100% Rust, 100% agnostic. Runs on $10 hardware with <5MB RAM.

### How it works

ZeroClaw is a Rust-native autonomous AI assistant runtime built on a trait-driven architecture where every core system (providers, channels, tools, memory, tunnels) is a swappable trait. It ships as a single binary with a secure-by-default runtime featuring strict sandboxing, explicit allowlists, and workspace scoping. It supports OpenAI-compatible providers, multiple chat channels, a full-stack memory system with vector search, a Gateway API, and a Python companion package (`zeroclaw-tools`). It also supports an AIEOS identity system for persistent agent identity.

### Getting Started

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

### Pros

- Lean Rust binary (~3.4MB) with fast cold starts and very low memory footprint - competitive with or better than PicoClaw.
- Fully swappable architecture (trait-based) means providers, channels, tools, and memory backends can all be replaced without forking.
- Secure by design: pairing, strict sandboxing, explicit allowlists, workspace scoping - built with known OpenClaw CVEs (e.g., CVE-2026-25253) in mind.
- No vendor lock-in: OpenAI-compatible provider support plus pluggable custom endpoints.
- Built by Harvard/MIT/Sundai.Club community with active Reddit (r/zeroclawlabs) and Telegram communities.
- One-click bootstrap script simplifies setup significantly.

### Cons

- Rust-based setup is more complex than Python alternatives (nanobot) for non-systems developers; requires Visual Studio Build Tools on Windows.
- Reddit users note it needs a better "app-like" experience - the Rust config is still too raw for non-technical users without a Web UI or interactive TUI.
- Smaller community and ecosystem compared to nanobot or PicoClaw at launch.
- Benchmark comparisons vs OpenClaw can be misleading if one tool is loaded with plugins and the other is bare.
- Still early-stage; some features (e.g., WhatsApp Business Cloud API) require additional manual setup.

---

---

## nanobot

- REPO: https://github.com/HKUDS/nanobot
- README: https://github.com/HKUDS/nanobot/blob/main/README.md
- Description: The Ultra-Lightweight OpenClaw - a personal AI assistant delivering core agent functionality in just ~4,000 lines of Python code, 99% smaller than Clawdbot's 430k+ lines.

### How it works

nanobot is a Python-based AI assistant framework from HKUDS (Data Intelligence Lab @ HKU). It implements the core OpenClaw agent loop - providers, channels, tools, memory, scheduled tasks - in a minimal, readable codebase (~4,000 lines). It supports MCP (Model Context Protocol), multiple LLM providers (OpenRouter, Claude, DeepSeek, Qwen, MiniMax, vLLM, etc.), chat platforms (Telegram, Discord, Slack, Email, QQ, Feishu), cron scheduling, and ClawHub skill integration. Configuration is via `~/.nanobot/config.json`.

### Getting Started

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

### Pros

- Extremely approachable for Python developers - ~4,000 lines of clean, readable code that is easy to understand, modify, and extend for research.
- Very fast to get running: "a working AI assistant in 2 minutes" per the README.
- Rapidly growing community (17,800+ GitHub stars); actively maintained by a university research lab (HKU).
- Supports a wide range of LLM providers and chat platforms out of the box.
- MCP support, ClawHub skill integration, and memory system redesign make it increasingly production-capable.
- Excellent for researchers and students wanting to understand agent internals without wading through 430k lines.

### Cons

- Python runtime means higher memory and slower startup compared to Go/Rust/Zig alternatives (PicoClaw, ZeroClaw, NullClaw).
- Not as mature or feature-complete as full OpenClaw; some advanced skills and integrations are missing.
- Security hardening is ongoing - multiple post-release patches (v0.1.3.post7 etc.) indicate the security surface is still being worked out.
- Rapid release cadence (multiple versions per week) can make it hard to track breaking changes.
- Reddit users note it is better for prototyping/research than production deployments at this stage.

---

---

## TrustClaw

- Website: https://www.trustclaw.app/
- Description: A cloud-based managed AI agent focused on security, providing an alternative to running potentially vulnerable local agents like OpenClaw.

### How it works

TrustClaw functions as a cloud agent executing tasks through Large Language Models (LLMs). It positions itself as a secure alternative to local agents by utilizing OAuth-based authentication and sandboxed execution environments. This architecture creates a managed environment that prevents the AI from having broad, unrestricted access to the user's local filesystem and shell, mitigating risks associated with executing potentially risky AI-generated code locally. Certain components of the project also involve objective telemetry and review systems to evaluate AI agent performance.

### Getting Started

1. Visit the TrustClaw website (trustclaw.app).
2. Sign up and authenticate using the provided OAuth mechanisms to securely connect necessary services.
3. Configure the agent within the web interface to define permissions and access controls.
4. Interact with the managed agent through the provided platform interface.

### Pros

- **Enhanced Security:** The fundamental architecture focuses on sandboxing and OAuth, significantly minimizing the risk of local system compromise compared to running an agent on a personal machine with broad permissions.
- **Zero Local Setup:** As a cloud-managed service, it removes the complexity of local installation, dependency management, and maintaining daemon processes.
- **Managed Integrations:** Connecting integrations via OAuth within a sandboxed environment provides a safer and often more user-friendly experience than managing plaintext API keys locally.

### Cons

- **Cloud Dependency:** As a centralized service, you must trust the provider with your data and workflows; it lacks the absolute privacy of a fully local setup.
- **Vendor Lock-in:** Relying on a specific managed service could lead to lock-in compared to open-source, locally run alternatives.
- **Potentially Limited Access:** By design, the sandboxed environment restricts what the agent can do, meaning it might not be able to perform deep system-level tasks that a local agent could achieve.

---

---

## Moltworker

- REPO: https://github.com/cloudflare/moltworker
- Description: An open-source middleware solution to run the OpenClaw (Moltbot) agent entirely on Cloudflare's serverless edge infrastructure.

### How it works

Moltworker replaces the need for local hardware (like a VPS or Mac Mini) by orchestrating several Cloudflare services to run the agent. It utilizes Cloudflare Workers for compute, Sandbox containers for isolated execution, AI Gateway for routing LLM requests, Browser Rendering for web automation tasks, and R2 object storage for persistent conversational memory and state. The entire setup is secured natively using Cloudflare Zero Trust Access.

### Getting Started

1. You need a Cloudflare account with a Workers Paid subscription (starting around $5/month) to access features like Browser Rendering and Sandbox.
2. Clone the repository: `git clone https://github.com/cloudflare/moltworker`
3. Follow the implementation guide in the repo to provision the necessary Cloudflare resources (Workers, R2 buckets, Zero Trust).
4. Deploy the middleware using Wrangler (`npx wrangler deploy`).
5. Configure your OpenClaw agent to communicate with the Moltworker endpoints.

### Pros

- **Infrastructureless:** Eliminates the need for maintaining local hardware, dealing with uptime, or managing traditional Linux servers.
- **Enterprise-Grade Security:** Benefits from Cloudflare's native DDoS protection, global edge network, and Zero Trust Access right out of the box.
- **Feature Parity:** Aims to keep full feature parity with standard Moltbot/OpenClaw integrations, including messaging apps and complex browser automation capabilities.

### Cons

- **Vendor Lock-in:** Ties your entire agent architecture into the Cloudflare ecosystem.
- **Complexity:** Requires familiarity with Cloudflare's somewhat complex suite of developer services (Workers, R2, Zero Trust, Wrangler CLI) to set up and troubleshoot.
- **Proof-of-Concept:** It's largely positioned as a proof-of-concept for Cloudflare's Developer Platform showcasing how their tools can run AI agents, meaning long-term dedicated support might vary compared to community-driven OpenClaw forks.

---
