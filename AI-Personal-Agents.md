## Personal AI Agent Landscape - 2026

Personal AI agents are assistants that run on their own computer in the cloud and keep working after you close the app. This page summarizes public announcements and reporting.

### The products

| Group                    | Products                                                          | What they are                                                                 |
| ------------------------ | ----------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Big-platform hosted      | Muse (Meta), Dots (OpenAI), Gemini Spark (Google), Grok Bot (xAI) | Hosted agents on a cloud computer, reached through apps or messaging          |
| Messaging-first startup  | Instinct                                                          | Messaging-led assistant with persistent cloud execution                       |
| Open-source, self-hosted | OpenClaw, Hermes Agent (Nous Research)                            | Run on your own hardware, with configurable models and messaging integrations |

## Product Offerings:

- **Muse** ([announcement](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)): per-app permissions, approval for sensitive actions, an audit trail, and a separate Sentinel system that screens outbound activity. [Stripe&#39;s Link integration](https://stripe.com/gb/newsroom/news/stripe-helps-meta-muse-shop-with-link) handles agent checkout.
- **Dots** ([announcement](https://openai.com/index/introducing-dots/)): a primary Dot on a cloud computer, with approval rules and read-only access for background research - a clean split between gathering information and acting on it.
- **Gemini Spark** ([announcement](https://blog.google/innovation-and-ai/products/gemini-app/next-evolution-gemini-app/)): an always-on agent paired with proactive Daily Briefs - it surfaces work, not just answers.
- **Grok Bot** ([announcement](https://x.ai/news/introducing-grok-bot), [docs](https://docs.x.ai/grok-bot/overview)): positioned as always-on AI teammates, though the docs say Bots share one computer, so a named "specialist" isn't necessarily an isolated environment.
- **Instinct** ([early reporting](https://techcrunch.com/2026/08/24/instincts-powerful-ai-assistant-is-raising-privacy-and-security-concerns/)): drew scrutiny over consent, retained email and prompt injection. Lesson: make authorization and deletion observable, don't rely on a conversational promise.
- **OpenClaw**: readable memory files and community skills give users control and extensibility. Its own [ClawHub analysis](https://openclaw.ai/publications/clawhub-security-signals.pdf) covers malicious skills; [VirusTotal scanning](https://openclaw.ai/blog/virustotal-partnership) helps but isn't a guarantee.
- **Hermes Agent** ([Nous Research](https://github.com/NousResearch/hermes-agent)): builds reusable skills from experience and manages persistent memory - useful, but learned routines and remembered facts still need boundaries.

### The pattern

Every major entry converges on the same feature set: a persistent cloud computer, messaging as the interface, proactive check-ins, long-term memory, and reusable skills. **They agree on capability; they differ on control:**

1. **Who decides when the agent acts alone** - explicit rules (Muse, Dots), learned judgment (Grok Bot), or per Instinct's reported incidents, sometimes nobody.
2. **Where the agent and your data live** - hosted is convenient but requires trusting the company; self-hosted gives control but offloads security work onto the user.
3. **One agent or a team** - Muse and Instinct ship one agent; Grok Bot ships teams; Dots has promised them.
4. **Where new abilities come from** - taught by demonstration, written by the agent itself, or pulled from a marketplace; each opens a different attack surface.

Capability is close to a commodity. Control is the differentiator.

### State of the market

**Working well enough to be assumed:**

- Persistent cloud execution (Muse, Dots, Spark, Grok Bot, Instinct)
- Messaging as the front door
- Connections to email, calendar and common services

**Still unsolved:**

- **Reliability on long tasks** - a 15-step task fails if any step does, and CAPTCHAs or 2FA prompts stop agents cold
- **Trust** - users don't yet have good instincts for when to let an agent act alone, and early incidents have made them warier
- **Cost** - a computer per user is expensive; most launches sit behind $100–$300/month tiers or invite lists (Muse's free tier is the main exception)

**Who's being served:** Dots and Grok Bot skew toward work; OpenClaw and Hermes serve developers who can self-host. Muse and Instinct are the only major agents aimed squarely at everyday households - a gap worth noticing.

---

### The autonomy ladder

| Rung                 | What the agent does                                   | Example                                      |
| -------------------- | ----------------------------------------------------- | -------------------------------------------- |
| 1. Observe           | Notices and tracks; takes no external action          | Spots a school form due Friday               |
| 2. Suggest           | Recommends a next step                                | "Want me to fill in the form?"               |
| 3. Draft             | Prepares output; user submits                         | Fills a form for review                      |
| 4. Act with approval | Executes after an explicit yes                        | Books the approved dentist slot              |
| 5. Act and report    | Executes within a previously authorized, narrow scope | Adds a confirmed appointment to the calendar |

The more costly and less reversible an action, the lower the rung it should sit on.
