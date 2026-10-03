# AI Models — Decision Models

Decision models (also called **System One models**, after TypeSafe AI's terminology) are a new class of model that produce **typed, probabilistic decisions** instead of generated text. They emerged in late 2026 around TypeSafe AI's Jev and a rapidly growing ecosystem of open-weight alternatives.

## Summary

A general-purpose LLM generates strings; a decision model consumes a **state** (text, JSON, images, or video) plus a **schema of typed questions** and returns a probability for every allowed option of every question — typically in a single forward pass, with no free-form generation and no output parsing.

```text
State + typed questions in → probabilities / choice / confidence out
```

Common question types:

- `choice` — pick one of N named options (routing, classification)
- `noul` — yes/no returned as a probability (guardrails, verification)
- `score` — a point on an ordered scale you describe (triage, judging)

Key characteristics of the style:

- **Structured output by construction** — the response is typed and schema-constrained, so software consumes it directly without parsing or validation layers
- **Calibrated probabilities** — confidence is part of the result, enabling deterministic thresholds, escalation rules, and human handoff
- **Fast and cheap** — single-pass scoring runs in tens of milliseconds; even "thinking" variants only reason when uncertain
- **Zero-shot schemas** — categories don't need to appear in training data; you describe the options in plain words
- **Complementary to LLMs** — the application (or a generative model) still owns reasoning, workflow, and side effects; the decision model supplies fast, calibrated judgment calls inside that loop

Notable variants include Fastino's **GLiDE**, a "thinking decision model" that makes a fast initial assessment then allocates additional reasoning when the leading option is uncertain — extending the pattern to multi-hop, reasoning-intensive decisions.

## Evaluating Suitable Use Cases

Decision models fit where software needs several related judgments from the same input, with predictable structure, latency, and uncertainty estimates. Good candidates:

- **Model/agent routing** — route requests by destination, complexity, or escalation level with probabilities
- **Tool calling** — select from a permitted tool set and capture arguments as structured records
- **Guardrails and safety** — evaluate safety, harm type, and escalation jointly; constraints prevent contradictory combinations (e.g. `safe` + `prompt_injection`)
- **Workflow branching and triage** — support queues, ticket routing, intent detection, email triage
- **Context pruning** — decide which context is relevant, returning exact character spans
- **LLM-as-a-judge** — express rubric criteria as categorical or ordinal questions with distributions
- **Browser/computer use and games** — evaluate current state to pick the next action from a legal-move list
- **High-volume map-reduce decisions** — cheap per-item classification over large datasets

Poor fits:

- Open-ended generation, explanation, or dialogue (use a generative LLM)
- Multi-step reasoning at tiny model sizes — small decision models make calibrated choices, not chains of reasoning (GLiDE's adaptive thinking is the exception)
- Irreversible high-impact actions without deterministic policy checks and human review around the score

Evaluation checklist: calibration on your domain, behavior on ambiguous/out-of-distribution inputs, threshold and escalation policy, latency under concurrency, schema evolution, and auditability. Useful benchmarks: the [Decision Index](https://clef-evals.workers-ai-mle.workers.dev) suite (38 benchmarks, chance-adjusted skill scores), JevBench's hard tier, Fastino's [Fast Decisions](https://huggingface.co/datasets/fastino/fast-decisions) classification suite, and TypeSafe's [workflow evals](https://evals.typesafe.ai/).

## Jev (TypeSafe AI)

The originating System One model and the reference point for the category — the API schema (`state` + `questions` → `answers` with probabilities) that most other decision models now implement. API-only, frontier-scale, positioned as a "function call" returning typed probabilistic decisions.

- [Introducing System One Models & Jev — TypeSafe AI blog](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
- [TypeSafe AI docs](https://docs.typesafe.ai/) · [Console](https://console.typesafe.ai/) · [Workflow evals](https://evals.typesafe.ai/)
- See the dedicated wiki page: [AI-Models-Jev](./AI-Models-Jev.md)

## Clef & Clef-Flash (Cloudflare)

Cloudflare's open-weight decision models, released October 2026 and hosted on Workers AI — the first models trained by the Workers AI team. **Clef** is a 27B multimodal model; **Clef-Flash** is a 9B variant post-trained from Qwen3.5-9B with its vision encoder plus a joint schema head that scores all options of all questions in one forward pass. Both accept state as text, JSON, images, or video, are fully Jev/SystemOne API-compatible, and are released under Apache 2.0. Cloudflare reports Clef leading the Decision Index, with Clef-Flash at ~39 ms median latency vs ~524 ms for Jev's API. Cloudflare also offers an RL fine-tuning service to adapt Clef to customer workloads.

- [Clef-Flash — Hugging Face](https://huggingface.co/Cloudflare/clef-flash) · [Clef — Hugging Face](https://huggingface.co/Cloudflare/clef)
- [Announcement — Cloudflare blog](https://blog.cloudflare.com/clef-decision-models/)
- [Workers AI docs](https://developers.cloudflare.com/workers-ai/models/clef/) · [Changelog](https://developers.cloudflare.com/changelog/post/2026-10-01-clef-workers-ai/)
- [Decision Index leaderboard](https://clef-evals.workers-ai-mle.workers.dev)

## GLiNER2.5-Decide (Fastino)

A 340M-parameter **encoder-based** open-weight decision model — deliberately compact and non-generative. Given text and a schema of typed questions, it returns valid answers with probabilities, confidence scores, and constraint-feasibility metadata. A constrained decoder searches for the highest-scoring *joint* assignment across questions, so related decisions stay consistent under declared rules (implications, exclusions, cardinality, ordinal bounds). It also extracts character-level spans, relations, and structured records in the same forward pass, supports full or LoRA fine-tuning, and runs on CPUs (167 ms p50) or GPUs (38 ms p50 on a V100). Apache 2.0, air-gap deployable. On Fastino's 17-dataset Fast Decisions suite it scored 60.1% average, beating 4B-class decoder baselines.

- [GLiNER2.5-Decide — Hugging Face](https://huggingface.co/fastino/GLiNER2.5-Decide)
- [Announcement — Fastino blog](https://fastino.ai/blog/gliner-2-5-decide-open-weight-decision-model)
- [Fastino docs](https://docs.fastino.ai/) · [Demo library](https://fastino.ai/models/demo-library) · [API](https://agent.fastino.ai)

## GLiDE (Fastino)

Billed as the first **thinking decision model**: it produces a fast probability distribution first, then allocates additional reasoning when the leading result is uncertain — combining System One-style typed outputs with adaptive compute for difficult decisions. Scores 64.81 on the official Decision Index scorer vs Jev's published 57.91, leading on 31 of 38 benchmarks, with the largest gains in reasoning-intensive tasks (CLadder 88.7% vs 72.6%, CRUXEval 92.6% vs 73.0%). 40k-token context for policies, contracts, and large application state. API-only via Fastino.

- [Introducing GLiDE — Fastino blog](https://fastino.ai/blog/introducing-glide-the-first-thinking-decision-model)
- [Fastino API](https://agent.fastino.ai/) · [Docs](https://docs.fastino.ai/)

## Jeff models (community, mstrasser)

A family of tiny, fully local decision models fine-tuned for zero-shot classification: **Jeff-Qwen3.5-0.8B**, **Jeff-Qwen3.5-2B**, and **Jeff-Gemma4-E2B** (2B effective). You describe the situation and list options in plain words; Jeff returns calibrated probabilities from a single forward pass (~22–29 ms per decision on a workstation GPU, ~28 ms on an M4 Max). Uses the Jev/SystemOne request format (`choice`, `noul`, `score`); the v1.1 Qwen variants support option lists up to 254 items. Trained entirely on local hardware from the open-source AutoJev recipe; Apache 2.0. Approaches Jev's published benchmark scores on classification and grounding, though it trails on reasoning-heavy benchmarks — expected at this size. Short domain fine-tunes help substantially (31.7% → 95.8% held-out accuracy in the author's example).

- [Jeff-Gemma4-E2B — Hugging Face](https://huggingface.co/mstrasser/Jeff-Gemma4-E2B) · [Jeff-Qwen3.5-0.8B](https://huggingface.co/mstrasser/Jeff-Qwen3.5-0.8B) · [Jeff-Qwen3.5-2B](https://huggingface.co/mstrasser/Jeff-Qwen3.5-2B)
- [Jeff server code — GitHub](https://github.com/firelex/jeff)
- [AutoJev training recipe — GitHub](https://github.com/denis-pplx/autojev)

## Decision Model Directories

[systemonemodels.org](https://systemonemodels.org)

## Example Uses

Community projects and demos built on decision models (mostly Jev and Jev-compatible systems). The largest directory is [systemonemodels.org/examples](https://systemonemodels.org/examples/) (~740 entries), with curated lists at [yibie/awesome-jev](https://github.com/yibie/awesome-jev), [wuyoscar/jev-skill](https://github.com/wuyoscar/jev-skill), and [Anil-matcha/awesome-jev-by-typesafe](https://github.com/Anil-matcha/awesome-jev-by-typesafe).

### Real-time control and agents

- [browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast) — fast browser agent where Jev picks the operation and DOM element in a single request; a small LLM is only invoked when text needs typing. ~19k stars; flight-search demo in ~7s
- [yatharth1706/jev-automation](https://github.com/yatharth1706/jev-automation) — "Jev Voice Browser": spoken commands are transcribed live, Jev decides the intent in ~100–500 ms, and a Playwright-driven Chromium executes the action
- [ellistev/typesafe-minecraft-demo](https://github.com/ellistev/typesafe-minecraft-demo) — Minecraft player controlled by Jev with a live decision dashboard
- [nekuda-ai/WindTunnel](https://github.com/nekuda-ai/WindTunnel) — WebMCP website-tool selection with a published browser benchmark (49/49 tasks)
- [thelau/jev-tetris](https://github.com/thelau/jev-tetris) · [fhshaik/typesafe-mario](https://github.com/fhshaik/typesafe-mario) — game-playing decision loops; the Jeff models ship similar Doom/Frogger/Pac-Man demos
- [jarrodwatts/jev-trader](https://github.com/jarrodwatts/jev-trader) · [zadescoxp/Jev-Trades](https://github.com/zadescoxp/Jev-Trades) — trading-decision loops with confidence-gated actions (paper/dry-run modes)

### Coding agents and developer tools

- [typesafe-ai/skills](https://github.com/typesafe-ai/skills) — official TypeSafe agent skill for Claude Code, Codex, etc.
- [jkudish/jev-mcp](https://github.com/jkudish/jev-mcp) — MCP server exposing ten Jev judgment tools (choice/noul/score/batch) to agents
- [DevMortimer/pi-warden](https://github.com/DevMortimer/pi-warden) — checks agent drift, loops, and unsupported "done" claims
- [devagrawal09/jev-review](https://github.com/devagrawal09/jev-review) — structured code-review decisions
- [tamaratran/fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction) · [kunchenguid/compact-adviser](https://github.com/kunchenguid/compact-adviser) — deciding when to compact agent context
- [GhalebDweikat/winnow](https://github.com/GhalebDweikat/winnow) — recoverable tool-output filtering / context pruning
- [0xNatoshi/jev-codex-router](https://github.com/0xNatoshi/jev-codex-router) · [suenot/codex-jev-router](https://github.com/suenot/codex-jev-router) — routing between models/agents

### Data, search, and content

- [realZachi/pg-jev](https://github.com/realZachi/pg-jev) — PostgreSQL extension for semantic (decision-based) SQL queries
- [kylemclaren/jevql](https://github.com/kylemclaren/jevql) · [kylemclaren/jevsearch](https://github.com/kylemclaren/jevsearch) · [kylemclaren/jevpdf](https://github.com/kylemclaren/jevpdf) — CLI semantic evaluation, ⌘K search re-ranking, and PDF querying
- [trungdq88/youtube-sponsor-detection](https://github.com/trungdq88/youtube-sponsor-detection) — detecting sponsored segments in videos
- [gtaras7/typesafe-jev](https://github.com/gtaras7/typesafe-jev) — CV-screening workbench: typed questions per candidate, readable composite scoring, re-scores in ~20 ms when the role policy changes
- [etweisberg/jev-ui](https://github.com/etweisberg/jev-ui) — React components (`Branch`, `Rank`, `Gate`) that let a decision model choose and gate UI views

### Open reimplementations and local runtimes

- [TheoLeeCJ/SemIf](https://github.com/TheoLeeCJ/SemIf) (formerly openjev) — running a Jev-style decision model locally on a single RTX 3090
- [vinnylarouge/jevlike](https://github.com/vinnylarouge/jevlike) — trains a small model to emit one probability per option in a single pass; ships Doom, chess, and Wikispeedia demos
- [razorback16/openjev](https://github.com/razorback16/openjev) · [ekzhang/openjev-sglang](https://github.com/ekzhang/openjev-sglang) · [zhengxuyu/litjev](https://github.com/zhengxuyu/litjev) — other local Jev-style implementations

## Related pages

- [AI-Models-Jev](./AI-Models-Jev.md)
- [AI-Models-In-Browser](./AI-Models-In-Browser.md)
- [AI-Local-Development-Models](./AI-Local-Development-Models.md)
- [AI Agentic Architectures](./AI-Agentic-Architectures.md)
