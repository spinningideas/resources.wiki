# AI-powered software factories

An AI software factory is an automated system that takes written software requirements, plans the necessary changes, writes the code, verifies the application against independent tests, and merges the result without manual keyboard work. The operator files an issue or provides a product requirements document. The system inspects the request against project rules, writes the implementation, verifies the software in an isolated runtime environment, and opens or merges a pull request.

The concept originates from lights-out manufacturing, where physical factories run continuously without human workers on the floor. In software engineering, Dan Shapiro coined the term "dark factory" to describe a pipeline where humans provide specifications and automated agent workflows deliver working software.

---

## What and why: Understanding AI software factories

### Moving from chat assistants to autonomous pipelines

First-generation AI coding tools act as interactive pair programmers. A developer sits at the keyboard, prompts a chat interface, inspects generated diffs, and manually runs local tests. This interactive workflow improves individual typing speed, but the developer remains the bottleneck for every change.

An AI software factory shifts the paradigm from interactive prompting to trigger-driven, autonomous execution:

- **Trigger-driven operation.** Work starts automatically from an issue tracker, a product requirements document, a scheduled timer, or an upstream webhook.
- **Asynchronous 24/7 execution.** The system runs on remote servers, processing issues, generating branches, and running test suites continuously.
- **Architectural focus for engineers.** Developers shift their primary responsibility from writing individual diffs to defining test harnesses, acceptance journeys, and operational boundaries.

### Architectural blueprint and core layers

A software factory separates the work into three distinct layers:

```
                       ┌──────────────────────────────────────────────┐
                       │               GOVERNANCE LAYER               │
                       │    MISSION.md | FACTORY_RULES.md | CLAUDE.md │
                       └──────────────────────┬───────────────────────┘
                                              │ Immutable Rules
                                              ▼
┌─────────────┐   Issue / Event   ┌───────────────────────┐  Issue Accepted  ┌────────────────────────┐
│  INCOMING   │ ────────────────► │  AGENT 1: TRIAGE      │ ───────────────► │  AGENT 2: IMPLEMENTOR  │
│ INPUT (PRD) │                   │  (Priority & Scope)   │                  │  (Code Editing Loop)   │
└─────────────┘                   └───────────────────────┘                  └───────────┬────────────┘
                                                                                         │ PR Created
                                                                                         ▼
┌─────────────┐     Auto-Merge    ┌───────────────────────┐   Needs Fix      ┌────────────────────────┐
│ DEPLOYED TO │ ◄──────────────── │  AGENT 3: VALIDATOR   │ ──────────────── │  FIX / RETRY WORKFLOW  │
│ PRODUCTION  │  (All Gates Pass) │  (Independent Holdout)│ (Max 2 Attempts) │  (Fresh Context Node)  │
└─────────────┘                   └───────────────────────┘                  └────────────────────────┘
```

1. **The workflow harness.** The workflow engine directs the pipeline. It handles deterministic tasks like checking git status, parsing labels, branching on error codes, creating isolated worktrees, and invoking coding agents in sequence. Examples include Archon.
2. **The execution agent.** The coding agent runs inside execution nodes. It reads files, executes shell commands, inspects terminal outputs, uses the GitHub CLI, and modifies source code. Examples include Claude Code and OpenAI Codex.
3. **The foundation model.** The language model handles code reasoning, planning, and contextual comprehension. Examples include GPT-6 Astra, Claude Sonnet, and Claude Opus. The harness routes simpler extraction tasks to smaller models and complex implementation tasks to larger reasoning models.
4. **Isolated workspaces.** Every task runs inside a dedicated `git worktree` or container, preventing file conflicts across parallel runs.

### The holdout principle and trust boundaries

The main challenge in autonomous coding is making sure you can trust a pull request that no human reviewed. Software factories solve this through strict process engineering:

- **The holdout principle.** The agent that writes the code cannot evaluate its own pull request. A separate validation agent inspects the raw git diff and tests the running application against acceptance criteria that the builder agent never saw. This separation prevents the coding agent from modifying tests or falsifying outputs to force a pass.
- **Immutable governance rules.** Governance files like `MISSION.md` and `FACTORY_RULES.md` define project boundaries. The system automatically rejects any pull request that attempts to alter these files.
- **Protected operational perimeter.** The factory cannot modify authentication logic, rate limiters, deployment configurations, or its own core workflows.
- **Fail-closed safety controls.** A local file or a GitHub label acts as a kill switch. If the status check fails to reach the API, the system halts execution immediately rather than continuing unchecked.

---

## Example systems and framework comparison

### Authoritative research sources

Several industry practitioners and research groups have documented the architecture and testing methods for automated software pipelines:

- **Dan Shapiro (CEO of Glowforge).** Shapiro introduced the concept of the dark factory for software, detailing how language models turn product specifications into pull requests through rigorous test gates.
- **Cole Medin (Creator of Archon).** Medin published the reference implementation at [ai-software-factory](https://github.com/coleam00/ai-software-factory) and demonstrated live deployments in [dark-factory-experiment](https://github.com/coleam00/dark-factory-experiment).
- **Martin Fowler and Thoughtworks.** Their research on continuous delivery emphasizes that generative AI in the software development life cycle requires deterministic regression boundaries and automated qualification gates.
- **Microsoft Research and GitHub.** Research on agentic architectures like AutoDev highlights the necessity of isolated sandboxes, issue-driven state machines, and independent evaluation agents.
- **Encore, Tempo, and Cortex.** Engineering teams exploring preview environments, event-driven pipelines, and enterprise scorecards for automated software factories.

### Comparing factory orchestration paradigms

Different organizations require different orchestration approaches depending on their scale, team structure, and governance needs:

1. **Archon (Deterministic open-source workflow harness).** Archon uses YAML-defined directed acyclic graphs to stitch agent prompts with deterministic shell scripts. It runs tasks inside isolated git worktrees on local machines or virtual private servers. It suits developers and engineering teams wanting full control without vendor lock-in.
2. **Tempo (Product-centric event-driven pipeline).** Tempo focuses on connecting customer feedback, bug reports, and product requirements directly to code generation. It uses specialized intake, reproduction, and review agents to turn upstream events into pull requests.
3. **Cortex (Enterprise operational governance platform).** Cortex provides the control plane for organizations running hundreds of autonomous agents. It tracks service topologies, team ownership, security compliance, and production readiness scorecards before code deploys.

### Technical comparison matrix

| Dimension | Archon | Tempo | Cortex |
| --- | --- | --- | --- |
| **Primary Audience** | Developers and open-source builders | Product teams and engineering leads | Enterprise platform and security teams |
| **Orchestration Model** | YAML workflow DAGs and shell scripts | Event-driven multi-agent pipelines | Service catalog and scorecard policies |
| **Primary Trigger** | GitHub issues, labels, and local crons | Slack alerts, webhooks, and issue trackers | Enterprise CI/CD and service provisioning |
| **Isolation Mechanism** | Git worktrees per task | Ephemeral worktrees and cloud containers | Cloud pipelines and staging environments |
| **Validation Approach** | Independent holdout nodes and runtime tests | Reproduction gates and review agents | Enterprise compliance audits and scorecards |
| **Deployment Model** | Self-hosted Linux servers or local machines | Managed cloud and hybrid environments | Enterprise SaaS and virtual private clouds |

---

## Cole Medin's factory framework and Archon

Cole Medin created an open-source framework and reference implementation that demonstrates how to build and operate a production-ready AI software factory.

### Reference repositories

- [coleam00/ai-software-factory](https://github.com/coleam00/ai-software-factory). The core framework and setup blueprint. It includes installation scripts, systemd service templates, doctor diagnostics, and runtime verification tooling.
- [coleam00/dark-factory-experiment](https://github.com/coleam00/dark-factory-experiment). A live reference web application built, tested, and maintained by autonomous agents. It documents label-based state transitions and multi-model benchmark results.
- [coleam00/Archon](https://github.com/coleam00/Archon). The underlying software development life cycle workflow engine that coordinates agent actions with deterministic scripts.

### Insights from the GPT-6 Astra demonstration

In the video [GPT-6 Astra Just Made AI Software Factories Real (Here's How to Run One)](https://www.youtube.com/watch?v=joKb_QMmglM), Medin explains why model capabilities and remote orchestration enable reliable software factories:

- **Model reasoning and intent.** Autonomous loops require models that understand user intent without making assumptions that drift from the requirements. Medin notes that GPT-6 Astra reliably follows instructions during multi-step planning and implementation tasks.
- **Remote 24/7 server execution.** Hosting the factory on a remote virtual private server allows the system to monitor repositories, process incoming issues, and run test suites continuously in the background.
- **Label-based state machine.** GitHub Issues and labels manage workflow state. The scheduler reads labels like `factory:triaging`, `factory:accepted`, `factory:in-progress`, and `factory:needs-fix` to dispatch the appropriate Archon workflow.

### The four project governance files

The framework relies on four specific files to keep the agents aligned:

- `MISSION.md`. Defines what the product does and explicitly lists features that are out of scope. The triage agent checks this list to reject out-of-scope requests before any code gets written.
- `harness/END-TO-END.md`. Documents existing user journeys in plain language. Journeys describe current behavior that must continue working after changes merge.
- `.factory/holdout/HOLDOUT.md`. Contains hidden validation scenarios. The builder agent cannot inspect these scenarios while writing code, which ensures that tests evaluate true functionality.
- `FACTORY_RULES.md`. Specifies process rules, quality floors, retry limits (maximum two fix attempts), and the list of protected files that agents cannot edit.

---

## Server setup and operations guide

This guide covers setting up and running Cole Medin's AI software factory on a remote Ubuntu server, based on the [server cheat sheet](https://github.com/coleam00/ai-software-factory/blob/main/docs/server-cheat-sheet.md).

### 1. Server prerequisites

You need:
- An Ubuntu 24.04 server with at least 8 GB of RAM.
- Git, Python 3.10 or newer, `bun`, and `uv` installed on the server.
- The GitHub CLI (`gh`) authenticated with the `workflow` scope.
- An authenticated coding agent such as OpenAI Codex or Claude Code.

### 2. Generate SSH keys and configure access

Generate an SSH key pair on your local machine and register the public key with your server hosting provider:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/factory -N ""
```

### 3. Lock down the server and install base tools

Configure the server firewall to allow only inbound SSH, HTTP, and HTTPS traffic. Then SSH into the server and run the bootstrap script:

```bash
ssh -i ~/.ssh/factory root@<vps-ip>
curl -sSL https://raw.githubusercontent.com/coleam00/ai-software-factory/main/bin/bootstrap-ubuntu.sh | bash
source ~/.profile
```

### 4. Complete browser authentications

Run the interactive browser authentications on the server.

**GitHub CLI:**

```bash
gh auth login --hostname github.com --git-protocol https --web -s workflow
gh auth setup-git
gh auth status
```

**Coding agent (OpenAI Codex):**

```bash
codex login --device-auth
codex exec "say hi"
```

*(Note: Enable "Device code authorization" under ChatGPT Security and Login settings).*

**Coding agent (Claude Code alternative):**

```bash
# On your local machine:
claude setup-token

# On the server, save the token and set the sandbox flag:
echo 'export CLAUDE_CODE_OAUTH_TOKEN=<token>' >> ~/.factory-env && chmod 600 ~/.factory-env
echo 'source ~/.factory-env; export IS_SANDBOX=1' >> ~/.profile && source ~/.profile
claude auth status
```

### 5. Install the factory in your application repository

Clone your application repository and initialize the factory:

```bash
gh repo clone <you>/<app> ~/<app>
git clone https://github.com/coleam00/ai-software-factory ~/ai-software-factory
cd ~/<app>
python3 ~/ai-software-factory/bin/factory.py init
```

Configure your model tiers in `~/.archon/config.yaml`:

```yaml
defaultAssistant: codex
assistants:
  codex:
    model: gpt-6-astra
    modelReasoningEffort: medium
tiers:
  small: { provider: codex, model: gpt-6-astra, effort: medium }
  medium: { provider: codex, model: gpt-6-astra, effort: medium }
  large: { provider: codex, model: gpt-6-astra, effort: high }
```

### 6. Configure runtime verification

Set up the runtime verification service and scenario files under `/root/private` with mode 700 permissions:

1. The test harness must start a fresh instance of the candidate build on an isolated local port.
2. The candidate root must refresh from the delivering checkout before each test run rather than pointing to a static directory.
3. The application must expose a `/build-id` endpoint returning the candidate commit digest so the verifier can confirm that the running process matches the pull request code.

### 7. Run a test issue and enable background scheduling

Verify the installation using the doctor command:

```bash
cd ~/<app>
python3 factory/consumer.py doctor
python3 factory/consumer.py list
```

File a test issue on GitHub, run one lifecycle in the foreground to observe execution, and approve the pull request. Once validated, enable the background timer service:

```bash
systemctl enable --now factory-timer.timer
```

### 8. Day-to-day operations and troubleshooting

- **Check factory status:** Inspect the timer journal to view recent ticks, active runs, and the running build ID:

```bash
journalctl -u factory-timer.service -n 50 --no-pager
```

- **Re-driving a held pull request:** If a pull request stops due to a merge queue check or qualification hold, inspect the hold comment on the pull request, fix the underlying issue, and run:

```bash
python3 factory/consumer.py redrive <pr-number>
```

- **Restoring pinned Archon source:** If the pinned Archon source is modified, the factory halts with `Factory refused: Pinned source has changes`. Restore the pristine state with:

```bash
rm -rf ~/.cache/factory/archon/<revision>
cd ~/<app> && python3 ~/ai-software-factory/bin/factory.py init
```

---

# AI Software Foundries & Software Factories

## Summary

The software engineering paradigm is undergoing a fundamental structural transition from **copilot-assisted interactive development** to **autonomous background production line architectures**. This shift is governed by two complementary frameworks:

1. **AI Software Foundries**: The upstream, platform-level enablement environments (models, data pipelines, context graphs, agent sandboxes) where specialized AI capabilities are designed, trained, and benchmarked ([Azure AI Foundry](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/), [HCLTech AI Foundry](https://www.hcltech.com/en-us/data-ai-foundry)).
2. **AI Software Factories**: The downstream, event-driven, autonomous execution harnesses ("dark factories" or lights-out pipelines) where AI agents consume requirements (PRDs, issues, logs), write code, run holdout validations, and merge pull requests with minimal human intervention ([Mastra AI Software Factory](https://mastra.ai/blog/software-factory), [Cole Medin / Archon](https://github.com/coleam00/archon)).

---

## 1. Architectural Distinction: Foundries vs. Factories

Understanding the distinction between an **AI Foundry** and an **AI Factory** is crucial for modern enterprise architecture:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             AI SOFTWARE FOUNDRY                             │
│       (Upstream Platform: Model Catalog, Data Fabrics, Context Graphs)       │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ Produces Agents, Tools, & Guardrails
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                             AI SOFTWARE FACTORY                             │
│      (Downstream Pipeline: Event-Driven Triage, Coding, Holdout & Merge)     │
└─────────────────────────────────────────────────────────────────────────────┘

```

* **The AI Software Foundry (The Tooling & Infrastructure Layer)**: Focuses on model choice, retrieval-augmented generation (RAG) engines, evaluation benchmarks, and enterprise security guardrails. It acts as the "foundry" where raw intelligence and enterprise knowledge are cast into production-ready agents ([Azure AI Foundry](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/)).
* **The AI Software Factory (The Production Line Layer)**: Focuses on process orchestration, state management, test-driven iteration, and autonomous handoffs. It converts incoming signals (tickets, alerts, PRDs) into validated shipped code through deterministic agentic pipelines ([Mastra AI Software Factory](https://mastra.ai/blog/software-factory)).

---

## 2. Leading Commercial Platforms & Implementations

### Enterprise AI Foundries

* **Microsoft Azure AI Foundry**: Unifies model catalogs (OpenAI, Meta, Mistral), agent SDKs, enterprise identity, and multi-agent orchestration into a single enterprise hub ([Azure AI Foundry](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/)).
* **Palantir AIP & Foundry**: Combines an enterprise "Ontology" (digital twin of business data and logic) with LLM action orchestrators to enable goal-oriented automation and simulation across complex environments ([Palantir Foundry for Energy](https://www.palantir.com/offerings/energy/)).
* **HCLTech AI Foundry**: Provides a modular, cloud-agnostic platform architecture to accelerate enterprise transition from experimental pilots to production-ready agentic pipelines ([HCLTech AI Foundry](https://www.hcltech.com/en-us/data-ai-foundry)).

### Autonomous AI Factory Engines

* **Cognition Labs (Devin / MultiDevin)**: Operates cloud-based sandbox environments equipped with Linux shells, code editors, and browsers. MultiDevin acts as an AI factory orchestrator, utilizing a manager agent to coordinate up to 10 worker agents on parallel tasks ([Cognition Research Breakdown](https://research.contrary.com/company/cognition)).
* **Tempo**: An event-driven AI software factory framework that triggers multi-agent coding pipelines directly from Slack customer feedback, issue trackers, and monitoring alerts ([Tempo Software Factory](https://www.tempo.new/software-factory)).
* **Encore & Cortex**: Provide isolated preview environments, golden paths, and enterprise scorecards to manage autonomous agent execution safely ([Encore AI Software Factory](https://encore.dev/articles/what-is-an-ai-software-factory), [Cortex Solutions](https://www.cortex.io/solutions/ai-software-factory)).

---

## 3. Open-Source Ecosystem & GitHub Repositories

The open-source community has produced several reference implementations demonstrating autonomous factory patterns, ranging from TypeScript agent harnesses to multi-repo prompt engines.

### Key Open-Source Repositories

| Repository | Focus & Architecture | Links |
| --- | --- | --- |
| **`coleam00/archon`** | Deterministic YAML-based DAG workflow engine designed to orchestrate background coding agents in isolated `git worktrees`. | [GitHub Repository](https://github.com/coleam00/archon) |
| **`coleam00/dark-factory-experiment`** | Live reference implementation of a dark factory running holdout validation, triage, and auto-merging via Archon. | [GitHub Repository](https://github.com/coleam00/dark-factory-experiment) |
| **`coleam00/ai-software-factory`** | Core setup blueprint and CLI installer for deploying 24/7 remote AI software factory harnesses on VPS instances. | [GitHub Repository](https://github.com/coleam00/ai-software-factory) |
| **`lee-to/ai-factory`** | Zero-config spec-driven development harness supporting multi-agent routing (Claude Code, Cursor, Windsurf, Codex CLI). | [GitHub Repository](https://github.com/lee-to/ai-factory) |
| **`dewantrie/ai-software-factory`** | Central factory engine generating platform-specific rules and prompt libraries across multi-tech polyrepos. | [GitHub Repository](https://github.com/dewantrie/ai-software-factory) |
| **`mastra-ai/mastra`** | TypeScript agent framework featuring built-in LibSQL storage, Sentry/GitHub integrations, and continuous factory workflows. | [Mastra Documentation](https://mastra.ai/blog/software-factory) |
| **`muhammadsami987123/AI-Software-Factory`** | Visual multi-agent development workspace structuring requirements, architecture, API plans, and reviews. | [GitHub Repository](https://github.com/muhammadsami987123/AI-Software-Factory) |

---

## Strategic Takeaways

* **Separate Foundries from Factories (Actionable)**: Establish Azure AI Foundry, Palantir, or custom RAG layers as your enterprise *Foundry* (knowledge & tool provisioner), while using engines like Archon, Mastra, or Devin as your execution *Factory* (code generation & PR pipeline) ([Azure AI Foundry](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/), [Mastra AI Software Factory](https://mastra.ai/blog/software-factory)).
* **Mandate Isolated Environment Sandboxing (Actionable)**: Factories fail when agents share runtime state. Enforce per-task isolation using `git worktrees`, Docker containers, or ephemeral cloud VMs ([GitHub - Archon](https://github.com/coleam00/archon), [Cognition Research Breakdown](https://research.contrary.com/company/cognition)).
* **Implement Non-Bypassable Quality Gates (Actionable)**: Enforce independent validation nodes where tests are evaluated in a fresh context, preventing implementation agents from editing unit tests to pass criteria ([GitHub - FACTORY_RULES.md](https://github.com/coleam00/dark-factory-experiment/blob/main/FACTORY_RULES.md)).

---

## Sources & Grounding

1. **Microsoft Azure Blog**: [Azure AI Foundry: Your AI App and Agent Factory](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/) — Platform analysis of Azure AI Foundry, agent services, and multi-agent orchestration.
2. **Mastra AI**: [How to Build an AI Software Factory with AI Agents in TypeScript](https://mastra.ai/blog/software-factory) — Technical breakdown of signal detection, triage, generation, and validation loops in TypeScript.
3. **Cole Medin (GitHub)**: [dark-factory-experiment](https://github.com/coleam00/dark-factory-experiment) & [Archon Workflow Engine](https://github.com/coleam00/archon) — Open-source reference implementations for autonomous software factories.
4. **Contrary Research**: [Cognition Business Breakdown & Founding Story](https://research.contrary.com/company/cognition) — Operational analysis of Devin and MultiDevin parallel agent execution.
5. **HCLTech**: [AI Foundry Managed Services](https://www.hcltech.com/en-us/data-ai-foundry) — Enterprise-scale data, infrastructure, and AI enablement framework.
6. **Palantir Technologies**: [Palantir Foundry for Energy & AIP](https://www.palantir.com/offerings/energy/) — Enterprise Ontology and decision-action integration layer.


