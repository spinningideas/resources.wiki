# Product Design and AI Agent Design using CIRCLES Framework

Below is a summary and explanation of the CIRCLES framework for product design, with example usage for AI agent design.

## Summary

**CIRCLES** is a seven-step framework for answering product design questions, created by Lewis C. Lin in *Decode and Conquer*. It's used both in PM interviews and as a real thinking tool: it forces you to understand the problem, the user and their needs *before* jumping to features - the most common failure mode in product design.

The steps:

- **C - Comprehend the situation:** Clarify the goal, the constraints and the context. What is it, who is it for, why do they use it? Never design a product you don't understand.
- **I - Identify the customer:** List the user segments, then pick one and justify the choice. Designing for everyone means designing for no one.
- **R - Report customer needs:** State what the chosen user actually needs - pain points and jobs-to-be-done, not feature requests.
- **C - Cut through prioritization:** Rank the needs by impact, frequency and feasibility, and pick the most critical one. "You can do anything, but not everything."
- **L - List solutions:** Brainstorm a range of genuinely different approaches - Lin suggests at least 10 ideas; breadth beats polish at this stage.
- **E - Evaluate trade-offs:** Weigh each solution's value, effort, risk and downsides. No solution is free of trade-offs; the question is whether they're acceptable.
- **S - Summarize recommendations:** State a clear recommendation: what to build, for whom, why, and how you'll measure success.

For **AI product design**, add an agent-specific question at every step:

- **C:** What can the agent access, and can it only read or also act?
- **I:** Consider risk tolerance alongside need and willingness to pay.
- **R:** Agents are useful when work crosses apps, people and time.
- **C:** Assess the capabilities needed for the chosen job.
- **L:** Include a non-agent alternative among the solutions.
- **E:** What does a wrong action cost, and can it be undone?
- **S:** Make the design concrete: journey, permissions, failures, metrics and rollout.

The running example below is a **personal AI agent** - an assistant that can read your messages and act on your behalf. (See [AI-Personal-Agents](AI-Personal-Agents.md) for the current landscape.)

---

## Step 1: Comprehend the situation

Before designing an agent, establish whose agent it is, what it can touch and what success looks like. "Personal AI agent" could mean a developer tool, an enterprise assistant or a consumer app - three different products.

### The clarifying questions to ask

#### 1. Company and existing surfaces

**Q:** "Are we designing this for a specific company, and does it already have products the agent could live inside, like a messaging app, an operating system or a productivity suite?"

*Why this matters:* Distribution decides a lot. Meta put Muse inside WhatsApp, OpenAI put Dots inside ChatGPT, and Google tied Spark to Gmail. An agent with no home has to win users from scratch.

#### 2. Consumer or work

**Q:** "Should I focus on people's personal lives, their work, or both?"

*Why this matters:* Work agents get IT admins, single sign-on and company data policies. Consumer agents get messy family logistics, personal email and no admin to clean up mistakes. The risks and the buyers are different.

#### 3. Access and authority

**Q:** "What can the agent touch? Only read email and calendar, or also send messages, make bookings and spend money?"

*Why this matters:* This is the most important question to settle. Read-only agents are summarizers with good timing. Agents that can send and pay are a different category of risk, with different legal exposure.

#### 4. Business goal

**Q:** "What's the main goal? Engagement with our existing apps, a new subscription line, or making our platform harder to leave?"

*Why this matters:* An engagement goal pushes toward a chatty, proactive agent. A subscription goal pushes toward measurable time saved, because people only pay for outcomes.

#### 5. Platform (Interaction surface)

**Q:** "Where do people interact with it: a standalone app, inside messaging, by voice, or on wearables?"

*Why this matters:* Approval flows look very different in a chat bubble versus a phone app versus smart glasses.

#### 6. Constraints

**Q:** "Any constraints to design around, like privacy regulation, liability for actions taken on the user's behalf, or compute budget?"

*Why this matters:* A personal agent runs a cloud computer per user and touches the most sensitive data people have. Cost and liability can kill a product that users love.

---

> 💡 Clarify permissions and liability before goals. "Who's responsible when the agent signs something" is easy to overlook, and raising it early shapes every later design decision.

### Example constraints

A worked example: assume you're a PM at a large consumer tech company with a popular messaging app. Focus on consumers. The agent can connect to email, calendar, messages and payments, but you decide how much autonomy it gets. The goal is weekly active delegation - people actually hand it tasks every week - and longer term a paid tier. Launch in the US. Privacy is non-negotiable.

Before moving on, summarize the context out loud: what's already solved in the market, what isn't, and who's already being served.

---

## Step 2: Identify the customer

A personal agent could serve almost anyone - that is why you need to choose. Segment users by core need, task frequency, willingness to pay and risk tolerance, then pick a primary segment and justify it, including who you're explicitly *not* serving first.

### Example: segmenting customers for a personal agent

| Segment                                         | Core need                                             | Task frequency | Willingness to pay                | Risk tolerance | Notes                                                                              |
| ----------------------------------------------- | ----------------------------------------------------- | -------------- | --------------------------------- | -------------- | ---------------------------------------------------------------------------------- |
| **Working parents running the household** | Keep family logistics from falling through the cracks | Daily          | Medium to high                    | Medium         | Many small, multi-step tasks across email, school apps, calendars and group chats. |
| **Solo professionals and freelancers**    | Inbox, scheduling, invoicing, follow-ups              | Daily          | High                              | Medium         | Overlaps with work agents like Dots.                                               |
| **Small business owners**                 | Customer replies, supplier orders, bookkeeping        | Daily          | High                              | Low            | Actions are often binding and legally consequential.                               |
| **Students**                              | Deadlines, applications, group projects               | Weekly         | Low                               | High           | Fun to design for, hard to monetize.                                               |
| **Older adults and their caregivers**     | Appointments, medications, bills, scam protection     | Daily          | Medium (often the caregiver pays) | Very low       | High value, but mistakes and misuse hurt the most.                                 |
| **Power users and tinkerers**             | Automate everything, customize deeply                 | Constant       | High                              | High           | Already served by OpenClaw, Hermes and Grok Bot.                                   |

#### Choosing the primary segment

**Working parents who run the household** stand out as the strongest first segment:

1. **Problem intensity is high:** Household admin is a second job. School forms, doctor appointments, birthday parties, renewals, bills, and the endless back-and-forth to coordinate two working adults and their kids.
2. **Daily frequency builds habit:** The work recurs every day, which is what a weekly delegation habit depends on.
3. **The work is right for an agent:** It's many small tasks, each spanning several apps and people and days, which is exactly where an agent beats a chatbot or a to-do list.
4. **There is a safer starting point:** Capturing tasks, preparing drafts and adding confirmed appointments are easier to constrain than payments or binding purchases.
5. **Messaging is a natural surface:** Families already coordinate in group chats and messaging apps, so an agent can meet them where the request appears.
6. **The market is open:** Work agents and developer agents aren't built for this person, and Muse and Instinct are the only direct competitors.

#### Why not power users first?

- They're tempting because they'll try anything and give great feedback. But they're already served, they'd push the product toward autonomy too early, and designing for them leads to a settings-heavy product that mainstream users won't touch.

#### Why not older adults first?

- The value is real, but so is the downside. Scam exposure, cognitive decline and shared financial control make it a harder first launch - a better later segment once safeguards are proven, with the caregiver in the loop.

#### Working parent persona

- has two school-age children and a full-time job
- coordinates the family calendar and most incoming requests
- spends roughly an evening a week on administration
- their biggest worry is the task they did not notice

---

## Step 3: Report customer needs

Translate the persona into concrete jobs-to-be-done - phrased as what the user is trying to accomplish, not as features. For an agent product, favor needs that span apps, people and time: those are the ones a chatbot or checklist can't already serve.

### Working parent's needs, stated as jobs

| #   | Need                                                                 | Today's workaround                                          | Why it's underserved                                                  |
| --- | -------------------------------------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| 1   | "Catch every request that lands on me, wherever it arrives"          | Skimming school emails, group chats, paper forms            | Requests arrive scattered across channels; no single inbox exists     |
| 2   | "Keep the family calendar true"                                      | Manual entry, asking a partner to double-check              | Appointments hide inside PDFs and message threads                     |
| 3   | "Coordinate with other people without the back-and-forth"            | Endless reply chains to book a plumber or plan a playdate   | Scheduling across households takes many small messages over days      |
| 4   | "Handle recurring admin on time"                                     | Reminders, sticky notes, memory                             | Renewals, permissions slips and bills recur but each needs a decision |
| 5   | "Remember what I agreed to"                                          | Searching old messages                                      | Commitments made casually in chat are the easiest to drop             |

The dominant thread: the pain isn't any single task - it's that *noticing, tracking and completing* the task is spread across five channels and two adults.

---

## Step 4: Cut through prioritization

Rank the needs on impact (how painful), frequency (how often), and fit (how suited to an agent - and to your constraints from Step 1).

| Need | Impact | Frequency | Agent fit | Risk if it goes wrong | Verdict |
| ---- | ------ | --------- | --------- | --------------------- | ------- |
| 1. Catch every request | High | Daily | High - read-only monitoring across channels | Low - a missed item is today's status quo | **Primary** |
| 2. Calendar stays true | High | Weekly | High - draft entries from forms/messages | Low - user confirms before it's added | **Primary** |
| 3. Coordinate with others | High | Weekly | Medium - requires sending messages on your behalf | Medium - an embarrassing message can't be unsent | Phase 2 |
| 4. Recurring admin | Medium | Monthly | Medium - needs payments or binding replies | Medium-high - money and commitments | Phase 2 |
| 5. Remember commitments | Medium | Daily | High - same channel-monitoring as #1 | Low | Fold into #1 |

**The cut:** solve needs 1 and 2 first - capture every request and keep the calendar true. Both are frequent, painful, read-heavy (low autonomy needed), and a wrong answer is cheap: a false positive costs a glance, not a purchase. Needs 3 and 4 require acting on the user's behalf, which is where trust, liability and error cost jump - deliberately defer them.

---

## Step 5: List solutions

Brainstorm widely before evaluating. Include at least one non-agent option - it keeps the honest question "does this need an agent at all?" on the table.

1. **Agent in the messaging app:** monitors connected email and chats, surfaces a daily digest of requests and draft calendar entries for one-tap confirmation.
2. **Proactive "catch-up" assistant:** messages you when it spots something - "School wants a permission slip signed by Friday. Draft it?" - rather than waiting for a digest.
3. **Family command center app:** a shared dashboard where all captured tasks, forms and dates live; both parents see the same queue.
4. **Voice-first capture:** forward anything to the agent or speak a task aloud; it files, dates and assigns it.
5. **Smart shared to-do (non-agent):** a better shared task list with integrations - no AI, just better plumbing between email and calendar.
6. **Paper-form scanner:** point the camera at school letters and forms; agent extracts dates, deadlines and required actions.
7. **Weekly planning session:** agent prepares a Sunday-evening review of the coming week - commitments, gaps, conflicts - instead of reacting in real time.
8. **Delegation marketplace:** the agent coordinates with other families' agents (or a human concierge) to settle scheduling directly.
9. **Browser co-pilot:** agent lives in the school portal and fills forms in place, with the parent watching.
10. **Email-only triage:** narrow scope - just school/activity emails, parsed into a clean task feed.

---

## Step 6: Evaluate trade-offs

Compare the leading candidates on value to the user, feasibility, cost of a wrong action and trust required.

| Solution | Value | Feasibility | Wrong-action cost | Key trade-off |
| -------- | ----- | ----------- | ----------------- | ------------- |
| 1. Messaging digest agent | High - covers needs 1, 2, 5 | High - read + draft only | Low - bad suggestions get dismissed | Slower to feel "magical"; a digest can become noise |
| 2. Proactive catch-up | High - feels like a real assistant | Medium - timing judgment is hard | Low-medium - a badly timed ping erodes trust | Great when right, irritating when wrong; notification fatigue |
| 3. Command center app | Medium - good visibility | High | Low | Asks users to adopt *another* app; fights the "meet them where they are" advantage |
| 5. Non-agent shared to-do | Medium | Very high | Very low | Solves tracking, not capture - the actual top pain |
| 8. Agent-to-agent scheduling | Very high long-term | Low - needs other agents to exist | Medium-high - commits you to things | Right destination, wrong first step; requires needs 3-4 autonomy |
| 9. Browser co-pilot | Medium-high | Low-medium - brittle portals | Medium | High maintenance per school portal; small reach |

**Call:** combine 1 and 2 - an agent that monitors channels, files requests into a shared queue, drafts calendar entries, and messages proactively only when a deadline is near. It stays at rungs 1-3 of the autonomy ladder (observe, suggest, draft); every act of record still gets a human yes. That bounds the wrong-action cost while the product earns trust for needs 3 and 4 later.

---

## Step 7: Summarize recommendations

Close with a concrete, checkable recommendation - not a recap of everything you considered.

**Recommendation:** Ship a household-admin agent inside the messaging app, aimed at working parents.

- **Journey:** Connect email and the school portal -> agent scans and files incoming requests -> daily digest + proactive nudge near deadlines -> one tap confirms a calendar entry or files the task -> Sunday weekly review.
- **Permissions:** read email/messages/calendar; *propose* calendar edits and drafts; no sending, booking or paying at launch. Per-source toggles and a full audit trail of everything it filed.
- **Failure handling:** every capture is dismissible in one tap; low-confidence extractions are flagged "check me"; nothing enters the calendar without confirmation; undo on every action.
- **Metrics:** weekly active delegation (primary goal from Step 1), capture precision (did filed items turn out to be real requests), confirmation rate on drafted entries, missed-deadline reports as the guardrail metric.
- **Rollout:** US, invite-only beta with working parents; expand autonomy (coordination, then payments) only after capture precision holds above a threshold for a full school term.

**Explicitly not built yet:** sending messages, spending money, agent-to-agent coordination - each is a later rung, gated on earned trust rather than on what's technically possible.

---

*Sources: Lewis C. Lin's CIRCLES Method ([overview](https://www.lewis-lin.com/posts/circles-method-what-each-step-actually-does/), [diagram](https://www.lewis-lin.com/posts/circles-method-diagram-updated-for-2022/)); [Product School guide](https://productschool.com/blog/skills/circles-framework-guide); [source article for the agent-specific framing](https://www.crackpminterview.com/i/222305920/step-1-comprehend-the-situation) (Steps 3-7 above reconstruct the standard method - the original's detail sits behind a paywall).*
