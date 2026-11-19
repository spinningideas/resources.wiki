## Answering AI product design questions with CIRCLES

Use **CIRCLES**, with an agent-specific question at every step.

- **C - Comprehend the situation:** Clarify the company, goal and constraints. What can the agent access, and can it only read or also act?
- **I - Identify the customer:** Segment users and pick one. Consider risk tolerance alongside need and willingness to pay.
- **R - Report customer needs:** Find jobs-to-be-done. Agents are useful when work crosses apps, people and time.
- **C - Cut through prioritization:** Compare impact, frequency, urgency and AI suitability. Assess the capabilities needed for the chosen job.
- **L - List solutions:** Generate genuinely different approaches, including a non-agent alternative.
- **E - Evaluate trade-offs:** Compare value, feasibility, trust, complexity and safety. What does a wrong action cost, and can it be undone?
- **S - Summarize recommendations:** Make the chosen design concrete: journey, permissions, failures, metrics and rollout.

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

Before moving on, summarize the context out loud: what's already solved in the market, what isn't, and who's already being served. (See [AI-Personal-Agents](AI-Personal-Agents.md) for the current landscape.)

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

*Note: detailed breakdowns for Steps 3–7 (report customer needs, prioritization, list solutions, evaluate trade-offs, summarize recommendations) are not captured here - the [source article](https://www.crackpminterview.com/i/222305920/step-1-comprehend-the-situation) continues behind a paid subscriber paywall.*
