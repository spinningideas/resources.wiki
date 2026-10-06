# Jev

[Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) is TypeSafe AI's first **System One Model**, a model class designed for fast, structured decisions that software can consume directly.

## What Jev is

Traditional large language models are primarily optimized to generate strings such as prose, code, or chat responses. Jev is designed instead to take unstructured information or structured program state and return **typed probabilistic decisions**.

TypeSafe AI describes Jev as a frontier-intelligence function call:

```text
Unstructured state in → typed probabilistic decisions out
```

The intended result is a model that can be embedded directly into software workflows without requiring an additional natural-language parsing and validation layer.

## System One model characteristics

According to TypeSafe AI, Jev is designed around:

- Structured outputs defined in advance
- Type-safe results
- Calibrated probabilities and confidence scores
- Parallel sampling rather than sequential token generation
- Fast response times suitable for software workflows and real-time applications
- Low output cost because it returns decisions rather than generated text
- Early-access availability

TypeSafe AI states that Jev gives up general string generation in exchange for speed, efficiency, structured decisions, and calibrated uncertainty. These are vendor claims and should be validated against independent production evaluations for a specific use case.

## Where Jev can be useful

Jev is intended for cases where software needs to make or support a decision rather than produce an open-ended response:

- Classification
- Routing
- Scoring
- Extraction into a known schema
- Risk or churn assessment
- Workflow branching
- Ranking and prioritization
- Verification and guardrails
- Jailbreak or policy detection
- Real-time application decisions
- Map-reduce processing over large datasets

A typical workflow can use Jev as a probabilistic decision step inside ordinary application code:

```text
Collect state
    ↓
Ask independent typed questions
    ↓
Receive probabilities and confidence
    ↓
Apply deterministic thresholds and business rules
    ↓
Route, score, verify, or escalate
```

This makes Jev complementary to traditional software logic. The application still owns the workflow, permissions, side effects, and final policy decisions; Jev supplies structured predictions or decisions within that workflow.

## Jev compared with general-purpose LLMs

| Dimension      | General-purpose LLM                             | Jev / System One approach                                 |
| -------------- | ----------------------------------------------- | --------------------------------------------------------- |
| Primary output | Generated strings                               | Typed structured values                                   |
| Sampling       | Sequential token generation                     | Parallel decision sampling                                |
| Integration    | Parse and validate model text                   | Consume the defined result type                           |
| Uncertainty    | Often inconsistent when prompted for confidence | Confidence and probabilities are part of the result       |
| Best fit       | Chat, writing, code, open-ended reasoning       | Classification, scoring, routing, verification, branching |
| Human role     | Often review generated output                   | Configure thresholds, rules, and escalation policies      |

This is not a replacement for every LLM workload. It is better understood as a specialized decision model for tasks where predictable structure, speed, and uncertainty estimates matter more than free-form generation.

## Workflow design pattern

The TypeSafe AI material emphasizes decomposing production workflows into many smaller, independent questions. A useful application pattern is:

1. Define the output schema and allowed decisions.
2. Break a large judgment into fine-grained questions.
3. Provide Jev with the relevant state and evidence.
4. Collect typed probabilities and confidence scores.
5. Apply deterministic thresholds and business rules in code.
6. Escalate low-confidence or high-impact decisions to a human.
7. Record the decision and outcome for evaluation and improvement.

This approach can make an AI-enabled workflow more observable and testable than asking a general model to produce an unconstrained explanation and then attempting to parse it.

## Resources

### Official

- [Introducing System One Models & Jev — TypeSafe AI Blog](https://typesafe.ai/blog/introducing-system-one-models-and-jev)
- [TypeSafe AI documentation](https://docs.typesafe.ai/)
- [TypeSafe AI Console](https://console.typesafe.ai/)
- [TypeSafe AI workflow evaluations](https://evals.typesafe.ai/)

## General Resources

- https://jevable.com/
- https://systemonemodels.org/
- https://www.shipwithjev.com/
- https://jevlist.ai
- - https://github.com/theaiautomators/jev-arena

### Community projects and collections

- [wuyoscar/jev-skill](https://github.com/wuyoscar/jev-skill) — An awesome collection of Jev use cases, workflows, and agent skills.
- [yibie/awesome-jev](https://github.com/yibie/awesome-jev) — A curated list of public projects, integrations, and discussions built on Jev, TypeSafe AI's System One model for typed decisions.
- [hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) — A collection of Jev skills for Hermes AI.

## Example Projects

- https://github.com/jkudish/jev-mcp
- https://jevlist.ai/projects/jevmeter
- https://github.com/anishfn/shapeshift + https://shapeshiftui.vercel.app/
- https://github.com/moritzkremb/jev-voice-browser
- https://github.com/browser-use/jev-ultrafast — A Jev model for browser automation.
- [jevbox](https://github.com/extend-hq/jevbox) — A production-ready API for Jev decision models with FastAPI, Pydantic, and Docker.
- [jev-automation](https://github.com/yatharth1706/jev-automation) — An automation framework for Jev decision models.
- [Jeff-Gemma4-E2B](https://huggingface.co/mstrasser/Jeff-Gemma4-E2B) — A Jev model for E2B sandbox automation.

## Evaluation considerations

Before using Jev in a production decision system, evaluate:

- Calibration quality for the target domain
- Performance on the organization's own data
- Behavior on ambiguous and out-of-distribution inputs
- False-positive and false-negative costs
- Confidence thresholds and escalation policy
- Schema evolution and backward compatibility
- Latency under realistic concurrency
- Data privacy, retention, and residency
- Monitoring, auditability, and reproducibility
- Fallback behavior when Jev is unavailable or uncertain

For high-impact decisions, keep deterministic policy checks and human review around the model rather than treating a confidence score as authorization to perform an irreversible action.

## Related pages

- [AI Resources](./AI-Resources.md)
- [AI Agent Skills](./AI-Agent-Skills.md)
- [AI Agentic Architectures](./AI-Agentic-Architectures.md)
- [AI-Enabled Company Solutions](./AI-Enabled-Company-Solutions.md)
