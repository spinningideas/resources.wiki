## Personal AI agents in 2026

Personal AI agents are assistants that run on their own computer in the cloud and keep working after you close the app. This page summarizes public announcements and reporting.

### The products

| Group                     | Products                                                          | What they are                                                                 |
| ------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Hosted by big platforms   | Muse (Meta), Dots (OpenAI), Gemini Spark (Google), Grok Bot (xAI) | Hosted agents on a cloud computer, reached through apps or messaging          |
| Messaging startup         | Instinct                                                          | Messaging-led assistant with persistent cloud execution                       |
| Open-source, self-hosted  | OpenClaw, Hermes Agent (Nous Research)                            | Run on your own hardware, with configurable models and messaging integrations |

## What each product offers

- **Muse** ([announcement](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/)): gives users per-app permissions, asks for approval before sensitive actions, and keeps an audit trail. A separate system called Sentinel screens its outbound activity. [Stripe's Link integration](https://stripe.com/gb/newsroom/news/stripe-helps-meta-muse-shop-with-link) handles checkout when Muse buys something.
- **Dots** ([announcement](https://openai.com/index/introducing-dots/)): runs a primary Dot on a cloud computer, with approval rules. Read-only access for background research keeps gathering information separate from acting on it.
- **Gemini Spark** ([announcement](https://blog.google/innovation-and-ai/products/gemini-app/next-evolution-gemini-app/)): an always-on agent paired with proactive Daily Briefs that surface work for the user rather than only answering questions.
- **Grok Bot** ([announcement](https://x.ai/news/introducing-grok-bot), [docs](https://docs.x.ai/grok-bot/overview)): positioned as always-on AI teammates, though the docs say Bots share one computer, so a named "specialist" isn't necessarily an isolated environment.
- **Instinct** ([early reporting](https://techcrunch.com/2026/08/24/instincts-powerful-ai-assistant-is-raising-privacy-and-security-concerns/)): drew scrutiny over consent, retained email, and prompt injection. The lesson is to make authorization and deletion observable, and not to rely on a conversational promise.
- **OpenClaw**: readable memory files and community skills give users control and extensibility. Its own [ClawHub analysis](https://openclaw.ai/publications/clawhub-security-signals.pdf) covers malicious skills. [VirusTotal scanning](https://openclaw.ai/blog/virustotal-partnership) helps but isn't a guarantee.
- **Hermes Agent** ([Nous Research](https://github.com/NousResearch/hermes-agent)): builds reusable skills from experience and manages persistent memory. Learned routines and remembered facts still need boundaries.

### The pattern

Every major product offers the same set of features: a persistent cloud computer, messaging as the interface, proactive check-ins, long-term memory, and reusable skills. The differences are about control:

1. **Who decides when the agent acts alone.** The options are explicit rules (Muse, Dots), learned judgment (Grok Bot), or sometimes nobody, per Instinct's reported incidents.
2. **Where the agent and your data live.** A hosted agent is convenient but requires trusting the company. A self-hosted agent gives you control but leaves the security work to you.
3. **One agent or a team.** Muse and Instinct ship one agent, Grok Bot ships teams, and Dots has promised them.
4. **Where new abilities come from.** Abilities can be taught by demonstration, written by the agent itself, or pulled from a marketplace. Each source opens a different attack surface.

Capability is close to a commodity, so control is what sets the products apart.

### State of the market

**Working well enough to be assumed:**

- Persistent cloud execution (Muse, Dots, Spark, Grok Bot, Instinct)
- Messaging as the way you reach the agent
- Connections to email, calendar and common services

**Still unsolved:**

- **Reliability on long tasks.** A 15-step task fails if any step fails, and CAPTCHAs or 2FA prompts can stop an agent completely.
- **Trust.** Users don't yet have good instincts for when to let an agent act alone, and early incidents have made them warier.
- **Cost.** A cloud computer for each user is expensive. Most launches sit behind $100 to $300 per month tiers or invite lists, and Muse's free tier is the main exception.

**Who's being served:** Dots and Grok Bot are aimed at work. OpenClaw and Hermes serve developers who can self-host. Muse and Instinct are the only major agents aimed at everyday households.

---

### The autonomy ladder

| Rung                 | What the agent does                                    | Example                                      |
| -------------------- | ------------------------------------------------------ | -------------------------------------------- |
| 1. Observe           | Notices and tracks, and takes no external action       | Spots a school form due Friday               |
| 2. Suggest           | Recommends a next step                                 | "Want me to fill in the form?"               |
| 3. Draft             | Prepares output, and the user submits                  | Fills a form for review                      |
| 4. Act with approval | Executes after an explicit yes                         | Books the approved dentist slot              |
| 5. Act and report    | Executes within a previously authorized, narrow scope  | Adds a confirmed appointment to the calendar |

The more costly and less reversible an action is, the lower the rung it should sit on.
