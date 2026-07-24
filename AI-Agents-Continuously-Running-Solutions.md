# AI Agents - Continuously Running Solutions

A survey of the emerging movement to run agents or **coworker agents** locally or on hosted platforms. These systems let users or companies keep an always-on AI assistant that can work with everyday tools, chat over common channels, and act alongside human teams or a single user.

## Table of Contents

- [AI Agents - Continuously Running Solutions](#ai-agents---continuously-running-solutions)
  - [Table of Contents](#table-of-contents)
  - [Hermes Agent](#hermes-agent)
  - [OpenClaw](#openclaw)
  - [Buzz](#buzz)
  - [OpenWorker](#openworker)
  - [General Hosting Options](#general-hosting-options)

## Hermes Agent

- **Website:** https://hermes-agent.nousresearch.com/
- **Detailed Documentation:** [AI-Agent-Tools-Hermes-Agent.md](https://github.com/spinningideas/resources/wiki/AI-Agent-Tools-Hermes-Agent)
- **Self-hosted:** Yes - install on your own server/VPS from source or curl. Repo: https://github.com/NousResearch/hermes-agent; Docs: https://hermes-agent.nousresearch.com/docs/
- **Hosted:** No dedicated managed service; designed to run on your own infrastructure.

Hermes Agent is a self-improving Python autonomous agent with persistent memory, scheduled automations, and messaging-platform reach.

## OpenClaw

- **Website:** https://openclaw.ai/
- **Detailed Documentation:** [AI-Agents-Tools-OpenClaw.md](https://github.com/spinningideas/resources/wiki/AI-Agents-Tools-OpenClaw)
- **Self-hosted:** Yes - run the Gateway on your own machine, VPS, or server. Source: https://github.com/openclaw/openclaw; Docs: https://docs.openclaw.ai/
- **Hosted:** No official fully-managed SaaS. Managed deployments are available through third-party providers (see [General Hosting Options](#general-hosting-options)).

OpenClaw is a local-first, multi-channel AI agent gateway. You install it locally and it becomes the bridge between messaging apps and your personal AI assistant.

## Buzz

- **Website:** https://buzz.xyz/
- **Repository:** https://github.com/block/buzz
- **Self-hosted:** Yes - build and run the open-source relay on your own infrastructure. Repo: https://github.com/block/buzz
- **Hosted:** Yes - sign up for a hosted community at https://buzz.xyz/
- **Description:** A workspace where humans and AI agents build together in shared rooms. Buzz is built on an open, signed-event protocol (Nostr) and supports both self-hosted relays and Block-managed hosting.

## OpenWorker

- **Website:** https://openworker.com/
- **Repository:** https://github.com/andrewyng/openworker
- **Self-hosted:** Yes - run the local desktop/server stack on macOS, Windows, or from source. Repo: https://github.com/andrewyng/openworker; Download: https://openworker.com/
- **Hosted:** No official cloud/hosted offering; it is local-first.
- **Description:** Andrew Ng's open-source desktop AI coworker that returns finished deliverables across everyday tools, not just chat. Bring your own model key or run local models with Ollama.

## General Hosting Options

Options that can host any of the above local/coworker agents. Each row notes whether the option is self-hosted (you control the box) or hosted (the provider manages it).

| Option | Self-hosted | Hosted | URL |
|---|---|---|---|
| Railway | No | Yes | https://railway.com |
| Hostinger VPS | Yes | No | https://www.hostinger.com/vps/openclaw-hosting |
| AWS EC2 / Bedrock | Yes | No | https://aws.amazon.com/ec2/ |
| Mac Mini | Yes | No | https://www.apple.com/mac-mini/ |
| Windows PC with WSL2 | Yes | No | https://learn.microsoft.com/windows/wsl/ |
| Docker / Linux VPS | Yes | No | https://www.docker.com/ |
