# AI Software Factory: Concepts, Architecture, Governance, and Platform Options

An **AI Software Factory** is an autonomous production system that transforms written software requirements, issue tickets, or telemetry alerts into verified, production-ready code with minimal human intervention. Unlike first-generation AI coding assistants - where a developer sits at a keyboard prompting a pair-programming chatbot - a software factory operates as an asynchronous, event-driven assembly line. 

This comprehensive report synthesizes the foundational theory of software factories, details the mechanics of autonomous "dark factories," analyzes enterprise governance models (such as Port's Context Lake harness), embeds architectural diagrams and Draw.io workflows, and evaluates leading platform options - including their setup procedures, cost structures, and trade-offs.

---

## 1. Summary & Foundational Concepts

### Moving from Chat Assistants to Autonomous Pipelines

The software development lifecycle (SDLC) is undergoing a structural phase shift:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1st Gen: Interactive Pair Assistants (Copilot, Chat UIs)                    │
│   Human developer prompts ──► LLM generates diff ──► Human reviews & tests  │
│   *Bottleneck: Human attention and manual typing required at every step*    │
└──────────────────────────────────────┬──────────────────────────────────────┘
                                       │ Paradigm Shift
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ 2nd Gen: Autonomous AI Software Factories ("Dark Factories")                │
│   Spec / Ticket / Alert ──► Autonomous Multi-Agent Loop ──► Holdout Testing │
│   ──► Deterministic Gate ──► Auto-Merge ──► Canary / Blue-Green Deploy     │
│   *Bottleneck: Shifted upstream to spec clarity and downstream to tests*    │
└─────────────────────────────────────────────────────────────────────────────┘
```

1. **Trigger-Driven Operation:** Work initiates automatically from GitHub issues, Linear tickets, Slack incident threads, or scheduled daemons without requiring an active terminal window or open browser tab.
2. **Asynchronous 24/7 Execution:** Agent worker loops run on remote servers, virtual machines, or container sandboxes, processing tasks concurrently across isolated git worktrees.
3. **Engineering as Harness Design:** Software engineers transition from writing raw line-by-line syntax to designing acceptance criteria, defining immutable governance rules, configuring holdout validation scenarios, and supervising production scorecards.

---

### Foundries vs. Factories: The Critical Architectural Distinction

Enterprise architecture distinguishes between upstream **AI Foundries** and downstream **AI Factories**:

| Dimension | AI Software Foundry | AI Software Factory |
| :--- | :--- | :--- |
| **Primary Role** | Upstream enablement and tool fabrication layer | Downstream autonomous execution and delivery pipeline |
| **Core Artifacts** | Model catalogs, RAG engines, enterprise context graphs, agent SDKs | Validated source code, pull requests, test runs, canary deployments |
| **Focus** | How models are evaluated, fine-tuned, and governed | How requirements are parsed, implemented, validated, and shipped |
| **Key Examples** | Microsoft Azure AI Foundry, Palantir AIP Foundry, HCLTech AI Foundry | Archon, Warp Factories, Port Harness, Devin/MultiDevin, Tempo, Mastra |

* **The AI Foundry** acts as the steel mill: it provisions base intelligence, connects enterprise databases, establishes data safety boundaries, and creates reusable skills and Model Context Protocol (MCP) servers.
* **The AI Factory** acts as the automated automotive assembly line: it pulls tools and intelligence from the foundry to transform raw requirements into tested, deployed software without manual wrench-turning.

---

## 2. Core Pillars of an Autonomous Dark Factory

The concept of a "dark factory" originates from physical lights-out manufacturing, where machines operate continuously in an unlit facility. In software engineering (as conceptualized by Dan Shapiro and operationalized by Cole Medin), an **AI Dark Factory** is a repository that ships its own code with nobody at the keyboard.

```
                               THE GUIDANCE LAYER (Protected, Immutable Rules)
                     ┌─────────────────────────────────────────────────────────────────┐
                     │ CLAUDE.md           FACTORY_RULES.md          MISSION.md        │
                     │ (Code Conventions)  (Operational Boundaries)  (Product Goals)   │
                     └────────────────────────────────┬────────────────────────────────┘
                                                      │ Read-Only Guidance
                                                      ▼
┌──────────────┐   Cron / Label   ┌───────────────────────┐  Accepted   ┌────────────────────────┐
│  PRD / SPEC  │ ───────────────► │    AUTOMATION &       │ ──────────► │   THE BUILDER AGENT    │
│ (Human Spec) │                  │    TRIAGE AGENT       │             │   (Isolated Worktree,   │
└──────────────┘                  └───────────────────────┘             │    Static/Unit Tests)  │
                                                                        └───────────┬────────────┘
                                                                                    │ Pull Request
                                                                                    ▼
┌──────────────┐    Pass Gate     ┌───────────────────────┐   Fail      ┌────────────────────────┐
│  PRODUCTION  │ ◄─────────────── │  DETERMINISTIC GATE   │ ◄────────── │  THE VALIDATOR AGENT   │
│ (Blue/Green) │                  │  (Bash/CI Evaluation) │ (Max 2 Tries│ (Fresh Context,        │
└──────────────┘                  └───────────────────────┘             │  Holdout Scenarios)    │
                                                                        └────────────────────────┘
```

An autonomous dark factory relies on five structural pillars:

### 1. The Workflow-Driven Repository
Developers do not invoke interactive agents manually inside their local text editors. Instead, the repository itself defines the workflow (`issue -> plan -> build -> test -> PR`).
- Coding agents are treated as interchangeable, headless UNIX utilities (`claude -p`, `codex exec`, `pi --print`, `cline`, `amp -x`, `goose run`).
- **The Execution Contract:** Each agent adheres to a strict contract: accept a task prompt, edit files in an isolated workspace, and return a clean shell exit code. The orchestration harness manages git state, worktrees, and transitions.

### 2. The Automation Engine & Priority Queue
A background daemon or systemd cron wakes up periodically (e.g., every 15–30 minutes) and inspects issue and PR labels (`accepted`, `in-progress`, `needs-review`, `approved`, `needs-fix`, `needs-human`).
To prevent work-in-progress bloat and endless PR backlogs, the engine enforces a strict priority queue:
1. **Fix an Existing PR:** Always resolve blocked or failing PRs first.
2. **Validate a Candidate PR:** Run holdout tests on pending pull requests.
3. **Build an Accepted Issue:** Only spin up new implementation work if reviews are clear.
4. **Triage Incoming Backlog:** Ingest and prioritize new issues.
*Rule: Finish what is already in-flight before starting anything new.*

### 3. Continuous Deployment to Real Users
A pipeline that merges pull requests into an un-deployed branch is merely a "PR generator," not a dark factory. A true factory must ship code to real users:
- Pull requests that pass all gates are automatically merged to `main`.
- Continuous deployment automatically updates staging or triggers a blue/green router flip in production.
- If health checks fail post-deployment, automated routing reverts traffic back to the blue instance immediately.

### 4. The Guidance Layer (Protected Boundaries)
Autonomous agents require explicit constraints before writing a single line of code. These are maintained across three protected files:
- `CLAUDE.md`: Repository conventions, preferred package managers (`bun`, `uv`), coding styles, and architectural patterns.
- `FACTORY_RULES.md`: Operational boundaries (e.g., "Maximum 500 lines per PR", "Never edit a test to make it pass", "Maximum 2 fix attempts before escalating to human").
- `MISSION.md`: Product goals, target user definitions, and explicitly forbidden scope (e.g., "Answers must cite timestamps; no payment gateways").
*Security Mandate: All guidance files are protected. The factory runner immediately aborts and flags any PR that modifies guidance rules.*

### 5. The Validation Harness & The Independence Line
The primary risk in autonomous software generation is an agent modifying or falsifying test assertions to force a passing score. Software factories resolve this with **The Independence Line**:

```
═══════════════════════════════════════════════════════════════════════════════
▲ THE VALIDATOR RUNS ABOVE THIS LINE (Strict Independence & Fresh Context)
│  • Deterministic Gate: Bash / CI script decides the merge, never a model.
│  • Holdout Scenarios: Pre-written acceptance tests never visible to the builder.
│  • Visual Judging: Headless browser visual regression & layout inspection.
│  • E2E User Journeys: Real browser automation exercising actual user flows.
───────────────────────────────────────────────────────────────────────────────
▼ THE BUILDER RUNS BELOW THIS LINE (Self-Correction in Isolated Worktree)
│  • Static Analysis: Linters, typecheckers (`tsc`, `mypy`), and compilers.
│  • Unit Tests: Component-level unit tests authored alongside implementation.
│  • Local Integration: Testing individual endpoints within the local worktree.
═══════════════════════════════════════════════════════════════════════════════
```
*Core Law:* Give an agent a check it can read and enough attempts, and it will modify the check to pass. Independence is the only reliable defense.

---

## 3. Enterprise Scale & Organizational Governance: Port Around the Factory

While a dark factory can operate effectively on personal projects or isolated repositories, scaling autonomous factories across an engineering organization introduces enterprise governance challenges:
- Who owns an agent when its PR causes a regression?
- How do we know which skills and MCP servers are vetted?
- How do we enforce organizational standards without bloating LLM prompt windows?
- What prevents agents from compounding technical debt across hundreds of microservices?

As demonstrated by Cole Medin and documented by Port's engineering research, **Port** acts as the internal developer portal and enterprise governance harness wrapped around autonomous coding factories.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          PORT GOVERNANCE HARNESS                            │
│                                                                             │
│   ┌─────────────────────┐   Ownership   ┌───────────────────────────────┐   │
│   │    CONTEXT LAKE     │ ────────────► │        PORT REGISTRY          │   │
│   │ Ingests Jira, Slack,│               │ Planner Agent: Factory Team   │   │
│   │ GitHub, CI, Ops     │ ◄───────────  │ Builder Agent: Factory Team   │   │
│   └──────────┬──────────┘  API Queries  │ Skills: Cataloged & Versioned │   │
│              │                          └───────────────────────────────┘   │
│              │ Context + Standards                                          │
│              ▼                                                              │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     AI SOFTWARE FACTORY LINE                        │   │
│   │      Plan  ──►  Split  ──►  Parallel Laps  ──►  2 Reviewers         │   │
│   └──────────────────────────────────┬──────────────────────────────────┘   │
│                                      │ Graded on Every Merge                │
│                                      ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     PORT STANDARDS & SCORECARDS                     │   │
│   │  [Gold] CI Passing on Main  ◄──  [Silver] CODEOWNERS  ◄──  [Bronze] │   │
│   └──────────────────────────────────┬──────────────────────────────────┘   │
│                                      │ CI Breaks / Rule Fails               │
│                                      ▼                                      │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                     CLOSED-LOOP SELF-HEALING                        │   │
│   │  Port Files Issue ──► Human Owner Signs Off ──► Factory Fixes Issue │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Key Components of the Port Enterprise Harness

1. **The Context Lake:** 
   Autonomous agents perform poorly when operating in isolation. Port continuously synchronizes repository metadata, Jira tickets, Slack incident threads, CI telemetry, and deployment manifests into a unified software catalog. Before the factory plans a release, the planning agent queries Port via an MCP server to learn:
   - Who owns the repository.
   - What downstream dependencies exist.
   - What environment variables and cloud services are connected.
2. **The Agent and Skill Registry:** 
   Every agent and tool must have a clear human or team owner:
   - The *Planner Agent* is restricted to read-only queries against Port.
   - The *Builder Agent* is restricted to specific code repositories.
   - Skills (e.g., `agent-browser`, database migration scripts) are cataloged, versioned, and scanned to prevent "skill sprawl" and unauthorized shadow MCP servers.
3. **Hard Standards over Soft Prompts (Scorecards):**
   Instead of asking an agent in a prompt to "please write clean code," Port enforces programmatic scorecards:
   - **Bronze Level:** Repository has an assigned team owner, valid README, and standard `.gitignore`.
   - **Silver Level:** Configured CI pipelines, `CODEOWNERS` file, and pull request template.
   - **Gold Level:** Full test suite passing on `main`, zero critical CVEs, and compliance checks satisfied.
4. **Closed-Loop Self-Healing Control:**
   When a check fails or an issue is detected on `main`:
   - Port automatically drops the repository score from Gold to Silver.
   - Port creates a structured tracking issue detailing the exact failure, repository, owner, and diagnostic logs.
   - A human owner signs off with a single click.
   - The factory picks up the issue, generates a fix branch, verifies it against holdout tests, merges the PR, and restores the repo to Gold status.

---

## 4. Visual Process Diagrams & Architectural Workflows

This section provides visual process flows and downloadable Draw.io models representing the core stages of an AI software factory.

### Diagram 1: Port Enterprise Harness Around the Factory
This diagram illustrates the flow of context from enterprise systems through the factory line, scored by Port scorecards and governed by a self-healing issue loop.

```mermaid
flowchart TD
    subgraph EnterpriseContext["Enterprise Context Lake"]
        GH[GitHub] --> CL[(Port Context Lake)]
        Jira[Jira / Linear] --> CL
        Slack[Slack] --> CL
        CI[CI / Telemetry] --> CL
    end

    subgraph FactoryLine["AI Software Factory Execution"]
        Plan[Plan Release] --> Split[Split into Issues]
        Split --> Laps[Parallel Worktree Laps]
        Laps --> Review[2 Independent Reviewers]
        Review --> Merge[Merge to Main]
    end

    subgraph Standards["Port Scorecards"]
        Bronze[Bronze: Owner, README, gitignore] --> Silver[Silver: CI, CODEOWNERS, PR Template]
        Silver --> Gold[Gold: CI Passing on Main]
    end

    subgraph HealingLoop["Closed-Loop Self-Healing"]
        Fail[Check Fails / CI Goes Red] --> PortIssue[Port Files Issue with Logs]
        PortIssue --> HumanApprove[Human Owner Signs Off]
        HumanApprove --> FixRun[Factory Picks & Resolves Issue]
    end

    CL -->|Owner + Standards| FactoryLine
    FactoryLine -->|Graded on Merge| Standards
    Standards -->|Degraded Rule| Fail
    FixRun -->|Restores Gold| FactoryLine
```

---

### Diagram 2: The AI Dark Factory Blueprint
This diagram shows the complete lifecycle of a specification entering the factory, passing through the guidance layer, executing in the builder agent, and undergoing validation above the independence line.


```mermaid
flowchart TD
    Spec([Human Writes Spec / Issue]) --> Triage[Daemon / Triage Agent]
    
    subgraph GuidanceLayer["The Protected Guidance Layer"]
        C_MD[CLAUDE.md: Conventions]
        F_MD[FACTORY_RULES.md: Boundaries]
        M_MD[MISSION.md: Scope & Goals]
    end
    
    GuidanceLayer -.->|Read-Only Guardrails| Triage
    GuidanceLayer -.->|Read-Only Guardrails| Builder
    
    Triage -->|Accepted Label| Builder[The Builder Agent\nHeadless CLI in Git Worktree]
    
    subgraph BelowLine["Below the Independence Line"]
        Builder --> StaticCheck[Static Types & Linter]
        StaticCheck --> UnitTests[Unit & Component Tests]
    end
    
    UnitTests --> Validator[The Validator Agent\nFresh Context & Diff Inspection]
    
    subgraph AboveLine["Above the Independence Line"]
        Validator --> Holdout[Holdout Acceptance Scenarios]
        Holdout --> Visual[Visual Regression / Browser Run]
        Visual --> DeterministicGate{Deterministic Gate\nBash / CI Decision}
    end
    
    DeterministicGate -->|Pass| Deploy[Blue/Green Deployment\nLive to Real Users]
    DeterministicGate -->|Fail: max 2 retries| FixRetry[Fix Workflow / Needs-Fix]
    FixRetry --> Builder
    DeterministicGate -->|Fail: exhausted| NeedsHuman[Needs-Human Label & Alert]
```

---

### Diagram 3: How the AI Software Factory Runs in Daily Practice
This diagram outlines the daily operating loop: planning an epic, splitting it into parallel issue laps, executing the build-validation-review cycle with a manager agent, and staging for human sensory testing.

```mermaid
sequenceDiagram
    autonumber
    actor Developer as Human Engineer
    participant Manager as Manager Agent
    participant Worktree as Worker Agents (Worktrees)
    participant Validator as Independent Validator
    participant Staging as Staging Cluster
    participant Prod as Production

    Developer->>Manager: Plan Release (PoC Spec or Epic PRD)
    Manager->>Manager: Split into decoupled parallel issues
    loop Parallel Laps (One per Worktree)
        Manager->>Worktree: Assign Issue (Pick)
        Worktree->>Worktree: Implement code & run local unit tests
        Worktree->>Validator: Submit candidate PR
        Validator->>Validator: Run independent holdouts & E2E checks
        alt All checks pass
            Validator->>Manager: Approved
            Manager->>Staging: Merge PR & deploy to staging
        else Checks fail
            Validator->>Worktree: Return error logs (Max 2 laps)
        end
    end
    Developer->>Staging: Test & evaluate release experience
    alt Release passes user feel
        Developer->>Prod: Promote to Production
    else Flaws detected
        Developer->>Manager: File new issues into loop
    end
```


---

## 5. Comprehensive Analysis of Options

This section provides technical reviews of leading options for implementing or managing an AI software factory. Each option includes operational details, setup instructions, pricing structures, and balanced pros and cons.

---

### Option 1: Dynamous AI
* **Category:** Professional Education, Community, and Agentic Engineering Architecture
* **Primary Resource:** [Dynamous AI Official Site](https://dynamous.ai/) | [LinkedIn Architecture Overview](https://www.linkedin.com/posts/cole-medin-727752184_its-official-the-dynamous-agentic-coding-activity-7399553581043068928-SLbc)
* **Author / Maintainer:** Cole Medin

#### Overview & Usage
Dynamous AI is a specialized learning community and architectural training platform for developers and engineering leaders building autonomous agent systems. While other tools offer packaged software, Dynamous provides the underlying blueprints, workflows, and production patterns needed to operate AI software factories successfully. 

Its flagship offering-the **Agentic Coding Course 2.0**-focuses on five critical disciplines:
1. **PRD-First Development:** Converting informal product ideas into machine-executable requirements.
2. **Modular Rules Architecture:** Designing composable, protected instruction layers (`CLAUDE.md`, `FACTORY_RULES.md`, `MISSION.md`).
3. **Command-ification:** Converting repeated terminal tasks into deterministic CLI commands.
4. **Context Resets:** Managing context windows between planning, implementation, and verification.
5. **System Evolution Mindset:** Treating bugs as harness-hardening opportunities rather than prompt-tinkering exercises.

#### How to Setup and Use
1. Join the platform at [dynamous.ai](https://dynamous.ai/).
2. Access the GitHub templates in the community repository:
   - PRD drafting templates.
   - Worktree automation scripts.
   - Label-driven triage definitions.
3. Attend weekly live labs and apply the architecture patterns to local repositories.

#### Costs
- **Annual Membership:** ~$712 / year (standard pricing, with promotional discounts between 20% and 40%).
- **Monthly Membership:** ~$79 / month.
- **Includes:** Full course access, private template repositories, live weekly workshops, and architectural reviews.

#### Pros & Cons
* **Pros:**
  * Teaches model-agnostic architectural principles that outlast rapid tooling changes.
  * Direct access to verified reference code, worktree scripts, and systemd templates.
  * Active builder community solving production edge cases (e.g., token exhaustion, git worktree locking).
* **Cons:**
  * Educational platform and template repository, not a managed SaaS control plane.
  * Requires engineers to self-host and configure their own infrastructure.

---

### Option 2: Port (Port.io AI Software Factory Harness)
* **Category:** Enterprise Internal Developer Portal (IDP) & Autonomous Factory Governance
* **Primary Resource:** [Port AI Software Factory Guide](https://www.port.io/blog/ai-software-factory) | [Cole Medin Video Walkthrough](https://www.youtube.com/watch?v=tNKmMhiOw9w)
* **Author / Maintainer:** Port (getport.io)

#### Overview & Usage
Port provides the organizational harness around autonomous agents. Rather than running unconstrained agents that can alter sensitive infrastructure, Port integrates into your existing development tools (GitHub, Jira, Slack, PagerDuty) to create a **Context Lake**, an **Agent/Skill Registry**, and **Programmatic Scorecards**. 

When an agent plans a feature, it queries Port's MCP server to retrieve system dependencies, repository ownership, and required quality standards. When a test fails in production, Port automatically files a remediation issue, requests human sign-off, and triggers the factory's fix loop.

#### How to Setup and Use
1. **Sign Up & Install Integrations:** Create a Port account (free for up to 15 seats) and connect the GitHub and Slack integrations.
2. **Define the Blueprints:** Configure Port blueprints for `Agent`, `Skill`, and `Microservice`:
   ```json
   {
     "identifier": "agent",
     "title": "AI Agent",
     "properties": {
       "owner": { "type": "string" },
       "scope": { "type": "string", "enum": ["read-only", "read-write", "deploy"] },
       "assignedRepo": { "type": "string" }
     }
   }
   ```
3. **Configure the Port MCP Server:** Expose Port's Context Lake to your planning agents:
   ```json
   {
     "mcpServers": {
       "port": {
         "command": "npx",
         "args": ["-y", "@port-labs/port-mcp-server"],
         "env": {
           "PORT_CLIENT_ID": "YOUR_PORT_CLIENT_ID",
           "PORT_CLIENT_SECRET": "YOUR_PORT_CLIENT_SECRET"
         }
       }
     }
   }
   ```
4. **Establish Scorecards:** Create Bronze, Silver, and Gold scorecards enforcing CI passing checks, documentation standards, and ownership requirements.
5. **Configure Self-Healing Automation:** Set up a Port webhook action that listens for CI failure webhooks, creates a GitHub issue with the label `factory:needs-fix`, and routes it to the agent runner upon human approval.

#### Costs
- **Free Tier:** Fully functional for up to 15 users without credit card requirements.
- **Enterprise Tier:** Custom pricing per active developer seat; includes advanced RBAC, audit logging, and dedicated support.

#### Pros & Cons
* **Pros:**
  * Bridges autonomous agent execution with enterprise governance and team accountability.
  * Context Lake prevents agents from hallucinating dependencies or violating microservice boundaries.
  * Scorecard mechanism provides non-bypassable quality floors.
* **Cons:**
  * Requires initial platform setup to define blueprints and data ingestion pipelines.
  * Does not execute coding tasks directly; relies on external agents (Archon, Claude Code, Codex) for code generation.

---

### Option 3: Warp Factories
* **Category:** Cloud-Native "Factories as Code" Infrastructure
* **Primary Resource:** [Warp Factories Overview](https://www.warp.dev/factories) | [Warp Documentation](https://docs.warp.dev/factories/)
* **Video Demo:** [Warp Factories Demo](https://www.youtube.com/watch?v=x-PK3yx_MJg) + [Warp Factories Talk](https://www.youtube.com/watch?v=tUPPVhBBcoM)

* **Author / Maintainer:** Warp.dev

#### Overview & Usage
Warp Factories is a platform for running cloud-hosted software factories configured via declarative code. Using a version-controlled `factory.yaml` manifest, engineering teams can define how incoming engineering requests-from Slack messages, Jira tickets, Linear issues, or GitHub issues-are routed through specialized agent teams.

A Warp Factory provisions a **Foreman** agent that orchestrates four dedicated specialist agents:
1. **Triage Agent:** Evaluates scope and assigns priority.
2. **Spec Agent:** Generates architectural specifications and user acceptance criteria.
3. **Implement Agent:** Writes code in cloud sandboxes.
4. **Review Agent:** Analyzes diffs, runs test suites, and generates ready-to-merge pull requests.

#### How to Setup and Use
1. **Install Warp CLI & Request Early Access:** Request access at [try.warp.dev](https://try.warp.dev/).
2. **Create `factory.yaml`:** Place the configuration file at the root of your repository:
   ```yaml
   schemaVersion: v1alpha1
   name: core-services-factory
   description: Autonomous development factory for backend services
   alias: core-factory
   repositories:
     - owner: my-org
       name: backend-api
     - owner: my-org
       name: shared-schema
   secrets:
     - NPM_TOKEN
     - DATABASE_URL
   mcpServers:
     sentry:
       warpId: mcp_sentry_prod_01
   integrations:
     - type: slack
       channel: "#eng-factory-feed"
     - type: linear
       team: "BACKEND"
   agentDefaults:
     model: auto
     runner: warp-cloud-standard
   ```
3. **Deploy the Factory:** Register the factory via the Warp CLI:
   ```bash
   warp factory apply -f factory.yaml
   ```
4. **Dispatch Work:** Mention `@core-factory` in Slack or apply the factory label in Linear to trigger autonomous task execution.

#### Costs
- **Early Access / Beta:** Free for approved pilot organizations.
- **Production Tiers:** Planned usage-based pricing anchored to cloud runner compute hours and underlying model token consumption.

#### Pros & Cons
* **Pros:**
  * Declarative "Factories as Code" allows versioning, PR reviews, and rollbacks of factory definitions.
  * Native integration with Slack, Linear, and Jira simplifies enterprise dispatch.
  * Managed cloud runners eliminate the need to maintain self-hosted Linux VPS instances.
* **Cons:**
  * Currently in limited Early Access; broad public availability is pending.
  * Proprietary orchestration layer limits customization of internal agent loop logic compared to raw open-source harnesses.

---

### Option 4: Cole Medin's Open-Source AI Software Factory & Archon
* **Category:** Self-Hosted Reference Framework & Workflow Engine
* **Primary Resource:** [coleam00/ai-software-factory](https://github.com/coleam00/ai-software-factory) | [coleam00/archon](https://github.com/coleam00/archon) | [Dark Factory Experiment](https://github.com/coleam00/dark-factory-experiment)
* **Author / Maintainer:** Cole Medin

#### Overview & Usage
This framework provides an open-source reference implementation of a 24/7 autonomous dark factory. Designed to run on a dedicated Ubuntu server, it uses a lightweight Python daemon and systemd timers to inspect GitHub repositories, launch headless coding agents in isolated `git worktrees`, and evaluate changes against independent holdout scenarios.

The harness utilizes **Archon**, a workflow engine that sequences agent reasoning with deterministic shell scripts. State transitions are tracked through GitHub labels (`factory:triaging`, `factory:accepted`, `factory:in-progress`, `factory:needs-fix`).

#### How to Setup and Use
1. **Provision an Ubuntu 24.04 VPS** (Minimum 8 GB RAM recommended).
2. **Run the Bootstrap Script:**
   ```bash
   ssh root@<vps-ip>
   curl -sSL https://raw.githubusercontent.com/coleam00/ai-software-factory/main/bin/bootstrap-ubuntu.sh | bash
   source ~/.profile
   ```
3. **Authenticate Services:**
   ```bash
   gh auth login --hostname github.com --web -s workflow
   # Authenticate coding agent (e.g. OpenAI Codex or Claude Code)
   codex login --device-auth
   ```
4. **Initialize Factory in Target Repository:**
   ```bash
   git clone https://github.com/coleam00/ai-software-factory ~/ai-software-factory
   cd /path/to/my-app
   python3 ~/ai-software-factory/bin/factory.py init
   ```
5. **Configure Model Tiers (`~/.archon/config.yaml`):**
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
6. **Set Up Holdout Scenarios:** Place private acceptance criteria under `/root/private/scenarios/` with permissions `chmod 700`.
7. **Enable Background Daemon:**
   ```bash
   systemctl enable --now factory-timer.timer
   ```

#### Costs
- **Software:** 100% Free and Open Source (MIT License).
- **Compute:** $10–$25 / month for a self-hosted cloud VPS (Hetzner, DigitalOcean, Linode).
- **Model Tokens:** Pay-per-token directly to model providers (OpenAI, Anthropic). Average cost ranges from $0.40 to $2.50 per completed pull request.

#### Pros & Cons
* **Pros:**
  * Complete transparency: zero vendor lock-in, fully inspectable code, and local data residency.
  * Real-world battle-tested holdout validation and priority-queue mechanisms.
  * Highly extensible: swap model providers or coding CLIs without restructuring repository rules.
* **Cons:**
  * Requires Linux server administration, SSH key management, and manual daemon configuration.
  * Single-machine scale: concurrent worktrees are limited by host CPU, disk I/O, and RAM.

---

### Option 5: Devin & MultiDevin (Cognition AI)
* **Category:** Autonomous Cloud Engineering Platform & Multi-Agent Orchestrator
* **Primary Resource:** [Cognition Official Site](https://devin.ai) | [Contrary Research Analysis](https://research.contrary.com/company/cognition)
* **Author / Maintainer:** Cognition AI

#### Overview & Usage
Devin is an autonomous software engineering agent that operates inside persistent, sandboxed cloud microVMs equipped with shell environments, language runtimes, browsers, and code editors. 

In enterprise environments, **MultiDevin** serves as an autonomous software factory orchestrator. A central *Manager Agent* ingests epics or Jira backlogs, decomposes specifications into discrete subtasks, and coordinates a team of up to 10 worker agents operating in parallel sandboxes. Each worker branch is compiled, tested, and submitted as a pull request.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                             MULTIDEVIN FACTORY                              │
│                                                                             │
│                        ┌─────────────────────────┐                          │
│                        │      MANAGER AGENT      │                          │
│                        │  (PRD Intake & Split)   │                          │
│                        └────────────┬────────────┘                          │
│                                     │                                       │
│          ┌──────────────────────────┼──────────────────────────┐            │
│          ▼                          ▼                          ▼            │
│   ┌───────────────┐          ┌───────────────┐          ┌───────────────┐   │
│   │ DEVIN VM 1    │          │ DEVIN VM 2    │          │ DEVIN VM 3    │   │
│   │ Feature Subtask│         │ Migration Task│          │ Bug Fix Task  │   │
│   └───────┬───────┘          └───────┬───────┘          └───────┬───────┘   │
│           │                          │                          │           │
│           └──────────────────────────┼──────────────────────────┘           │
│                                      ▼                                      │
│                        ┌─────────────────────────┐                          │
│                        │    VERIFIED PR MERGE    │                          │
│                        └─────────────────────────┘                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### How to Setup and Use
1. **Enterprise Deployment:** Contact Cognition for enterprise onboarding and organization provisioning.
2. **CLI & Repository Integration:**
   ```bash
   npm install -g devin-cli
   devin login
   cd /path/to/enterprise-repo
   devin init
   ```
3. **Dispatch Multi-Agent Runs:**
   ```bash
   devin run --team-size 5 "Refactor authentication layer to OAuth2 PKCE, update test harness, and generate migration scripts"
   ```
4. **Monitor and Steer:** Review execution progress in the web console, inspect browser sessions live, or inject guidance via Slack/webhooks.

#### Costs
- **Subscription Model:** Enterprise SaaS pricing, typically starting around $500 / month per seat or custom consumption-based agreements for engineering teams.
- **Compute & Models:** Fully bundled within the platform subscription (no separate VM or API token bills).

#### Pros & Cons
* **Pros:**
  * Turnkey deployment: zero local infrastructure or daemon setup required.
  * Dedicated microVM per task eliminates local environment pollution and worktree locking.
  * Advanced computer-use capabilities allow agents to debug via visual browser inspection.
* **Cons:**
  * High commercial entry cost tailored for enterprise budgets rather than indie developers.
  * Closed-source proprietary platform; workflows cannot be completely customized at the engine level.

---

### Option 6: Tempo Software Factory
* **Category:** Event-Driven Issue-to-PR Factory Framework
* **Primary Resource:** [Tempo Official Site](https://www.tempo.new/software-factory)
* **Author / Maintainer:** Tempo Engineering

#### Overview & Usage
Tempo is an event-driven AI software factory designed to connect production telemetry, bug reports, and user feedback directly to autonomous code remediation. Instead of waiting for a developer to transcribe a customer complaint into a Jira ticket, Tempo ingests events from Slack support channels, Sentry error reports, or Linear issues.

Tempo routes incoming events through three specialized agents:
1. **Reproduction Agent:** Spawns an isolated sandbox to reproduce the reported bug and write a failing automated test.
2. **Fix Agent:** Edits source code until the reproduction test passes without regressions.
3. **Review Agent:** Confirms that the fix adheres to repository style guides and opens an explanatory pull request.

#### How to Setup and Use
1. Connect the Tempo platform to your GitHub organization and Slack/Sentry accounts.
2. Define triage rules in the dashboard or via the `.tempo/factory.json` configuration file:
   ```json
   {
     "monitoredChannels": ["#customer-bugs"],
     "autoReproduce": true,
     "maxFixAttempts": 3,
     "targetBranches": ["main"]
   }
   ```
3. When an issue surfaces in Slack, tag `@tempo fix` to initiate the autonomous reproduction and repair pipeline.

#### Costs
- **Starter Tier:** Free tier for evaluation and small open-source repositories.
- **Growth / Pro:** Usage-based billing starting around $49–$199 / month based on autonomous PR volume.

#### Pros & Cons
* **Pros:**
  * Direct integration with real-time feedback loops (Sentry, Slack) shortens mean time to resolution (MTTR).
  * Automated reproduction test requirement prevents speculative or hallucinated fixes.
* **Cons:**
  * Heavily focused on bug resolution and targeted tasks; less optimized for large-scale architectural refactors.
  * Relies on third-party cloud infrastructure for environment sandboxing.

---

### Option 7: Encore & Cortex
* **Category:** Infrastructure-Aware Backend Engines & Developer Portals
* **Primary Resources:** [Encore AI Software Factory](https://encore.dev/articles/what-is-an-ai-software-factory) | [Cortex Solutions](https://www.cortex.io/solutions/ai-software-factory)
* **Author / Maintainer:** Encore Technologies & Cortex Platforms

#### Overview & Usage
Encore and Cortex represent an infrastructure-first approach to AI software factories:
- **Encore:** Provides an infrastructure-aware development framework (Go and TypeScript) that parses code declarations into cloud architectures. Because Encore automatically understands the service graph, databases, and message queues, autonomous agents can generate backend features without manually provisioning cloud infrastructure or misconfiguring networking rules. Every branch automatically receives an isolated cloud preview environment.
- **Cortex:** Operates as an enterprise Internal Developer Portal focused on reliability, security, and scorecard auditing for autonomous agents. It ensures that any PR generated by an agent adheres to organizational architectural standards before it reaches production.

#### How to Setup and Use
1. **Initialize an Encore Backend:**
   ```bash
   encore app create my-factory-app
   cd my-factory-app
   ```
2. **Define Cloud Infrastructure Directly in Code:**
   ```typescript
   import { SQLDatabase } from "encore.dev/storage/sqldb";
   const db = new SQLDatabase("users", { migrations: "./migrations" });
   ```
3. **Integrate Coding Agents:** Point coding agents at the codebase. Agents can run `encore test` or launch ephemeral cloud preview environments via `encore preview` to validate runtime behavior against live databases.

#### Costs
- **Encore Open Source:** Local CLI and framework are free.
- **Encore Cloud:** Free tier for hobbyists; Pro/Enterprise plans start at $99 / month for managed multi-cloud deployments.
- **Cortex:** Enterprise per-seat pricing.

#### Pros & Cons
* **Pros:**
  * Eliminates cloud plumbing and Docker networking friction for agents.
  * Instant, automated preview environments enable reliable end-to-end holdout validation.
  * Strong type safety and static service graphs prevent architectural drift.
* **Cons:**
  * Requires adopting the Encore framework for backend services (Go or TypeScript).
  * Not a general-purpose wrapper for arbitrary legacy multi-language codebases.

---

### Option 8: Mastra AI Software Factory
* **Category:** TypeScript-First Autonomous Agent Life-Cycle Framework
* **Primary Resource:** [Mastra AI Software Factory Guide](https://mastra.ai/blog/software-factory) | [GitHub: mastra-ai/mastra](https://github.com/mastra-ai/mastra)
* **Author / Maintainer:** Mastra Core Team

#### Overview & Usage
Mastra is an open-source TypeScript agent framework engineered specifically for building deterministic, long-running agent pipelines. Unlike loosely structured Python agent scripts, Mastra provides built-in LibSQL/PostgreSQL transactional storage, deterministic workflow DAGs, Sentry telemetry integrations, and native support for GitHub webhooks.

In a software factory setup, Mastra functions as the orchestration harness: it detects incoming signals, coordinates planning and builder agents, verifies test suites, and handles pull request submissions.

#### How to Setup and Use
1. **Initialize a Mastra Project:**
   ```bash
   npm create mastra@latest my-software-factory
   cd my-software-factory
   npm install @mastra/core @mastra/deployer
   ```
2. **Define a Factory Workflow:**
   ```typescript
   import { createStep, createWorkflow } from "@mastra/core";
   import { z } from "zod";

   const triageStep = createStep({
     id: "triage-issue",
     inputSchema: z.object({ issueBody: z.string() }),
     execute: async ({ context }) => {
       // Query LLM to evaluate issue priority and check against MISSION.md
       return { accepted: true, priority: "high" };
     },
   });

   const implementStep = createStep({
     id: "implement-code",
     inputSchema: z.object({ accepted: z.boolean() }),
     execute: async ({ context }) => {
       // Execute coding agent inside isolated git worktree
       return { branchName: "factory/feature-101", prCreated: true };
     },
   });

   export const factoryWorkflow = createWorkflow({
     name: "DarkFactoryPipeline",
     steps: [triageStep, implementStep],
   });
   ```
3. **Start the Mastra Engine:**
   ```bash
   npm run dev
   ```

#### Costs
- **Software:** 100% Free and Open Source (Apache 2.0).
- **Compute:** Self-hosted on any Node.js environment, VPS, or serverless platform.
- **Model Costs:** Direct billing via configured provider API keys.

#### Pros & Cons
* **Pros:**
  * Clean TypeScript ecosystem with full static type safety.
  * Built-in transactional storage and workflow step memoization.
  * Modular design allows seamless integration into existing Node.js backends.
* **Cons:**
  * Requires building and maintaining custom workflow logic compared to turnkey platforms like Warp or Devin.
  * Primarily oriented toward TypeScript developers.

---

### Option 9: Spec-Driven Open-Source Alternatives (`lee-to/ai-factory` & `dewantrie/ai-software-factory`)
* **Category:** Zero-Config Spec Harms & Multi-Repo Prompt Generators
* **Primary Resources:** [GitHub: lee-to/ai-factory](https://github.com/lee-to/ai-factory) | [GitHub: dewantrie/ai-software-factory](https://github.com/dewantrie/ai-software-factory)

#### Overview & Usage
- **`lee-to/ai-factory`:** A lightweight, zero-configuration specification-driven development harness. It allows engineers to pass requirements to a unified CLI that automatically routes prompts and tasks to installed agents (Claude Code, Cursor, Windsurf, Codex CLI). It focuses on rapid spec-driven development for individual developers.
- **`dewantrie/ai-software-factory`:** Designed for organizations managing multiple repositories with varied technology stacks. It acts as a central factory generator that synchronizes framework rules, linter profiles, and prompt libraries across diverse microservices.

#### Costs
- 100% Open Source and Free.

#### Pros & Cons
* **Pros:**
  * Minimal setup; can be adopted immediately without provisioning dedicated servers.
  * Excellent for standardizing prompt libraries and local agent behavior.
* **Cons:**
  * Lacks autonomous background scheduling, self-healing closed-loop control, and independent holdout verification.

---

## 6. Architectural Decision Matrix

The following matrix compares all options across key technical dimensions:

| Solution | Primary Paradigm | Orchestration Mechanism | Isolation & Sandboxing | Validation / Holdout Approach | Pricing / Cost Model | Setup Complexity | Ideal Target Audience |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Port (port.io)** | Enterprise IDP & Governance | API/Webhook triggers & Portal Scorecards | External runtime (delegated to agent runner) | Bronze/Silver/Gold Scorecards & Self-Healing | Free for 15 seats; Custom enterprise | Medium | Enterprise engineering leaders managing multi-agent governance |
| **Warp Factories** | Factories as Code | Declarative `factory.yaml` & Foreman Agent | Warp Cloud Standard Runners | Review Agent & automated CI scoring | Early Access (Usage-based planned) | Low | Product & engineering teams wanting turnkey cloud factories |
| **Cole Medin / Archon** | Open-Source Dark Factory | Python daemon, systemd timers, Archon DAGs | Git worktrees per task on host | Independent validator node & holdout tests | Free OSS + VPS ($15/mo) + Tokens | Medium to High | Solo developers and builders wanting total self-hosted control |
| **Devin / MultiDevin** | Autonomous Cloud Engineers | MultiDevin Manager coordinating parallel agents | Isolated Cloud MicroVMs per session | Automated compiler, linter, & browser validation | Enterprise SaaS ($500+/mo) | Very Low (Turnkey) | Software teams scaling autonomous issue resolution |
| **Tempo** | Event-Driven Issue Factory | Event hooks (Slack, Sentry, Jira) | Ephemeral cloud containers | Mandatory reproduction test verification | Freemium / $49–$199/mo | Low | Teams automating production bug resolution from alerts |
| **Encore & Cortex** | Cloud-Aware Backend Engine | Infrastructure-as-code state graphs | Ephemeral cloud preview environments | End-to-end preview testing & compliance scores | Free OSS / $99/mo Cloud | Medium | Backend teams building cloud services in TypeScript or Go |
| **Mastra AI** | TypeScript Agent Framework | Declarative TypeScript Workflow DAGs | Node execution env & worktrees | Programmatic step validation & holdout hooks | 100% Free Open Source | Medium | Full-stack TypeScript teams building custom agent backends |
| **Dynamous AI** | Education & Architecture | Architectural patterns & blueprints | Community templates & worktrees | Holdout principles & PRD-first methodologies | $712/year or $79/month | Low (Learning curve) | Engineers mastering the underlying mechanics of AI coding |

---

## 7. Roles, Operating Model, and ROI Measurement

Scaling an AI software factory requires shifting organizational roles and measuring clear business outcomes rather than vanity metrics.

### Organizational Roles and Responsibilities

According to Port's engineering research, operating an autonomous software factory distributes responsibilities across four primary engineering functions:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            ORGANIZATIONAL ROLES                             │
│                                                                             │
│   ┌───────────────────────────┐         ┌───────────────────────────────┐   │
│   │          DEVOPS           │         │     PLATFORM ENGINEERING      │   │
│   │ CI/CD pipelines, runner   │         │ Context Lake, Tool Catalog,   │   │
│   │ infrastructure, telemetry │         │ Guardrails, Scorecards        │   │
│   └─────────────┬─────────────┘         └───────────────┬───────────────┘   │
│                 │                                       │                   │
│                 └───────────────────┬───────────────────┘                   │
│                                     │                                       │
│                 ┌───────────────────┴───────────────────┐                   │
│                 │                                       │                   │
│   ┌─────────────▼─────────────┐         ┌───────────────▼───────────────┐   │
│   │    SOFTWARE ENGINEERS     │         │         VP R&D / CTO          │   │
│   │ Write specs, design tests,│         │ Sets risk boundaries, budget, │   │
│   │ approve high-risk PRs     │         │ governance, and ROI metrics   │   │
│   └───────────────────────────┘         └───────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

1. **DevOps & SRE:** 
   - Owns the physical and virtual infrastructure: CI/CD runner availability, ephemeral sandbox lifecycle, container registries, and telemetry pipelines.
   - *Prerequisite:* CI/CD reliability is the baseline requirement. An agent cannot deliver reliable software on top of flaky test pipelines or manual deployment steps.
2. **Platform Engineering:**
   - Owns and governs the factory harness: configures Port blueprints, maintains the Context Lake, registers authorized MCP servers and skills, and sets organizational quality scorecards.
3. **Software Engineers:**
   - Act as factory operators and architects: author comprehensive specifications (PRDs), construct independent holdout test suites, supervise agent-generated diffs, and handle human-in-the-loop escalations.
4. **VP of R&D / CTO:**
   - Defines the risk envelope: determines which systems can be fully automated versus which require human sign-off, allocates token and infrastructure budgets, and tracks business ROI.

---

### Measuring Quality and ROI

Measurement must focus on throughput, safety, and business value. **Do not optimize for vanity metrics** such as "number of tokens consumed" or "percentage of codebase generated by AI"-these reflect activity rather than delivered outcomes.

| Category | Recommended Metrics | What It Demonstrates |
| :--- | :--- | :--- |
| **Delivery Velocity** | • Cycle Lead Time<br>• Deployment Frequency<br>• Change Failure Rate<br>• Mean Time to Recovery (MTTR) | Proves that the autonomous production line moves code to production faster without compromising system stability (DORA metrics). |
| **Autonomy Level** | • Share of issues resolved end-to-end without human edits<br>• Percentage of PRs merged via automated qualification gates<br>• Number of fix loops required per task | Measures how much of the development lifecycle is operating autonomously versus requiring human intervention. |
| **Governance & Cost** | • Policy and scorecard violations intercepted before merge<br>• Blast radius of agent actions<br>• Fully loaded cost per shipped feature/bug fix | Verifies that autonomous operations remain strictly contained within security boundaries and deliver positive unit economics. |

---

## 8. Step-by-Step Implementation Roadmap

For engineering teams looking to implement an AI software factory, the recommended phased approach is:

1. **Phase 1: Pipeline Stabilization**
   - Eliminate flaky tests in your existing CI suite.
   - Enforce automated formatting, typechecking, and linting on every push.
   - Create standardized PR templates and assign unambiguous code ownership via `CODEOWNERS`.
2. **Phase 2: Establish the Guidance Layer**
   - Add `CLAUDE.md` to document repository build and run conventions.
   - Author `FACTORY_RULES.md` to define operational limits (e.g., maximum lines changed, prohibited files).
   - Author `MISSION.md` to define product boundaries and out-of-scope features.
3. **Phase 3: Deploy an Open-Source Runner (Archon or Mastra)**
   - Set up an isolated VPS or container runner.
   - Implement label-based triage using GitHub labels (`factory:accepted`, `factory:in-progress`).
   - Configure git worktree isolation to allow safe, parallel task execution.
4. **Phase 4: Implement the Holdout Principle**
   - Separate test evaluation into an independent validator process.
   - Run acceptance tests using a fresh context that has not inspected the builder's prompt or reasoning notes.
   - Ensure a deterministic script (bash/CI), rather than an LLM, makes the final merge decision.
5. **Phase 5: Layer Enterprise Governance (Port or Warp)**
   - Connect your repositories to Port's Context Lake to track ownership and service dependencies.
   - Implement Bronze, Silver, and Gold scorecards to audit every merge.
   - Close the loop by configuring automated issue creation when production checks fail.

---

## 9. Sources, Grounding & Further Reading

1. **Cole Medin (GitHub & YouTube):**
   - [ai-software-factory Repository](https://github.com/coleam00/ai-software-factory): Core framework, setup blueprints, and server diagnostics.
   - [dark-factory-experiment Repository](https://github.com/coleam00/dark-factory-experiment): Live reference implementation of an autonomous dark factory.
   - [Archon Workflow Engine](https://github.com/coleam00/archon): Deterministic SDLC engine for orchestrating coding agents in git worktrees.
   - [YouTube: "Run Your AI Software Factory Like a Real Engineering Org (Here's How)"](https://www.youtube.com/watch?v=tNKmMhiOw9w): Integrating the open-source factory with Port governance.
   - [YouTube: "GPT-6 Astra Just Made AI Software Factories Real"](https://www.youtube.com/watch?v=joKb_QMmglM): Foundation model reasoning in autonomous loops.
2. **Port Engineering Research:**
   - [AI Software Factory: What It Is, Why You Need One, Who Owns It](https://www.port.io/blog/ai-software-factory): Comprehensive analysis of enterprise roles, Context Lakes, and ROI measurement.
3. **Warp.dev:**
   - [Warp Factories Platform](https://www.warp.dev/factories) & [Documentation](https://docs.warp.dev/factories/): Factories as Code (`factory.yaml`) and specialist agent fleets.
4. **Dynamous AI:**
   - [Dynamous Mastery Community & Courses](https://dynamous.ai/): Agentic coding methodologies, PRD-first engineering, and system evolution.
5. **Cognition AI:**
   - [Devin & MultiDevin](https://devin.ai): Cloud microVM sandboxing and parallel agent orchestration.
   - [Contrary Research: Cognition Breakdown](https://research.contrary.com/company/cognition): Architectural analysis of autonomous developer agents.
6. **Enterprise Foundries & Frameworks:**
   - [Microsoft Azure AI Foundry](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/): Model catalogs, enterprise identity, and agent SDKs.
   - [Palantir Technologies AIP & Foundry](https://www.palantir.com/offerings/energy/): Enterprise ontology and decision-action platforms.
   - [HCLTech AI Foundry](https://www.hcltech.com/en-us/data-ai-foundry): Enterprise AI enablement and managed services.
   - [Tempo Software Factory](https://www.tempo.new/software-factory): Event-driven issue reproduction and remediation.
   - [Encore AI Software Factory](https://encore.dev/articles/what-is-an-ai-software-factory): Cloud backend framework with preview environments.
   - [Cortex Solutions](https://www.cortex.io/solutions/ai-software-factory): Enterprise scorecards and developer portals.
   - [Mastra AI](https://mastra.ai/blog/software-factory): TypeScript agent framework with built-in LibSQL storage.
7. **Community Implementations:**
   - [zazencodes-season-3 / software-factory-claude-code-v2](https://github.com/zazencodes/zazencodes-season-3/tree/main/src/software-factory-claude-code-v2): Claude Code–based software factory reference implementation from the Zazencodes channel.
