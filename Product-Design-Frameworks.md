## Product management frameworks

This page collects the frameworks PMs use in day-to-day work, grouped by the job each one does. No single framework covers all of product management, so the skill is picking the right tool for the situation. For the CIRCLES interview framework and a worked AI example, see [Product-Design-CIRCLES-AI-Agent](Product-Design-CIRCLES-AI-Agent.md).

### Prioritization frameworks

These decide what to build next. They differ on how much rigor they add and how fast they are to apply.

| Framework | Source | How it works | Best for | Worst for |
| --------- | ------ | ------------ | -------- | --------- |
| **RICE** | Intercom | Score each item as Reach x Impact x Confidence, divided by Effort | Ranking a backlog when reach varies a lot between items and you need a defensible order | Early discovery, before you have estimates |
| **ICE** | Sean Ellis | Impact x Confidence x Ease, each scored 1 to 10 | Quick triage of a shortlist by a small team | Complex trade-offs that need more structure |
| **MoSCoW** | Dai Clegg | Sort items into Must have, Should have, Could have, Won't have | Scoping a fixed-window release and aligning stakeholders | Ongoing prioritization with no deadline |
| **Kano model** | Noriaki Kano | Survey users to class features as basic expectations, performance features, or delighters | Understanding which features raise satisfaction versus which are simply expected | Sprint-level decisions; the surveys are slow |
| **GIST** | Itamar Gilad | Goals, Ideas, Steps, Tasks: a continuous experiment pipeline tied to annual goals | Teams replacing a committed feature roadmap with validated learning | Teams that must promise delivery dates |
| **Now/Next/Later** | Janna Bastow | A roadmap with three horizons instead of dates | Continuous-discovery teams and stakeholder alignment | Fixed-commitment planning |

Learn more: [Product Plan on RICE](https://www.productplan.com/glossary/rice-scoring-model/), [Itamar Gilad on GIST](https://itamargilad.com/the-tool-that-will-help-you-choose-better-product-decisions/), [SVPG on product roadmaps](https://www.svpg.com/product-roadmaps/).

### Measurement frameworks

These define what success looks like and how to track it.

| Framework | Source | What it measures |
| --------- | ------ | ---------------- |
| **AARRR (pirate metrics)** | Dave McClure | Acquisition, Activation, Retention, Referral, Revenue: the user lifecycle from first contact to paying |
| **HEART** | Google (Kerry Rodden) | Happiness, Engagement, Adoption, Retention, Task success: user experience quality rather than revenue |
| **North Star Metric** | Sean Ellis, popularized by Amplitude | The single metric that best captures the core value a product delivers, e.g., messages sent per team for Slack |
| **OKRs** | Andy Grove at Intel, popularized by John Doerr | Objectives (qualitative goals) paired with key results (measurable outcomes), usually set quarterly |
| **GAME** | PM interview practice | Goals, Actions, Metrics, Evaluations: a structure for "what metrics would you track" questions |
| **AARM** | Lewis C. Lin | Acquisition, Activation, Retention, Monetization: like AARRR without referral, aimed at metrics interview questions |

Learn more: [Google's HEART paper](https://research.google/pubs/measuring-the-user-experience-on-a-large-scale/), [Amplitude on North Star](https://amplitude.com/blog/product-north-star-metric), [Measure What Matters on OKRs](https://www.whatmatters.com/).

### Discovery frameworks

These structure the work of understanding the problem before committing to a solution.

| Framework | Source | Shape | Best for |
| --------- | ------ | ----- | -------- |
| **Jobs to be Done (JTBD)** | Clayton Christensen | "When [situation], I want to [motivation] so I can [outcome]": uncover the job a user hires the product to do | Ambiguous consumer questions and finding the real need behind a feature request |
| **Double Diamond** | UK Design Council | Discover, Define, Develop, Deliver: diverge on the problem, converge on it, diverge on solutions, converge to ship | Work that needs disciplined problem exploration before solutions |
| **Opportunity Solution Tree** | Teresa Torres | A tree with the outcome metric at the top, branching to customer opportunities, solution ideas, and tests | Continuous discovery and connecting experiments to a business goal |
| **Working Backwards (PR-FAQ)** | Amazon | Write the launch press release and FAQ before any design work. If you cannot write a compelling one-pager, the idea is not ready | Testing whether an idea is worth building at low cost |

Learn more: [Competing Against Luck on JTBD](https://jobs-to-be-done.com/), [Design Council on the Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/), [Product Talk on opportunity solution trees](https://www.producttalk.org/opportunity-solution-tree/), [Working Backwards by Bryar and Carr](https://www.workingbackwards.com/).

### Decision-making and habit frameworks

| Framework | Source | What it does |
| --------- | ------ | ------------ |
| **SPADE** | Gokul Rajaram | Setting, People, Alternatives, Decide, Explain: a written process for making and communicating a hard decision |
| **Eisenhower matrix** | Attributed to Eisenhower | Sort tasks on urgent and important axes: a triage tool when everything feels equally urgent, not a backlog method |
| **Hook Model** | Nir Eyal | Trigger, Action, Variable reward, Investment: the loop that builds a product habit, used for engagement and retention design |
| **Design Sprint** | Google Ventures | Map, Sketch, Decide, Prototype, Test in five days: compresses a Double Diamond into one week when the cost of a wrong build is high |
| **SWOT** | Albert Humphrey | Strengths, Weaknesses, Opportunities, Threats: a broad strategy snapshot |

Learn more: [Gokul Rajaram on SPADE](https://coda.io/@gokul-rajaram/gokuls-spade-framework), [Nir Eyal on the Hook Model](https://www.nirandfar.com/how-to-manufacture-desire/), [The Design Sprint](https://www.thesprintbook.com/).

### How the pieces fit

The interview frameworks and the working frameworks share one shape: diverge to explore, converge to decide. CIRCLES compresses a Double Diamond into a single answer, with its first four steps doing problem-space work and its last three doing solution-space work. JTBD supplies the needs for the "Report" step, RICE or ICE supplies the ranking for the "Cut" step, and a North Star metric supplies the success measure for the "Summarize" step.

---

## Lewis C. Lin

Lewis C. Lin is a product executive, author, and interview coach who made PM interview preparation a discipline of its own. He is the inventor of the CIRCLES Method and the author of *Decode and Conquer*.

### Background

- B.S. in computer science from Stanford, and an M.B.A. from Northwestern's Kellogg School of Management.
- Started in business development after college, then moved into product management after a reorganization.
- Led new AdWords product launches at Google, then served as Microsoft's Director of Product Management and Marketing, running the US search advertising business (over $1B in annual revenue).
- Founded JobReviews.com in 1999 and sold it to Job.com in 2001. Founded the interview coaching firm Impact Interview in Seattle, and is CEO of ManageBetter.
- Serves on the advisory board for the University of Washington's software product management program.
- Named by CNN as one of the "top 10 job tweeters you should be following," and featured in FOX, ABC News, the San Francisco Chronicle, The Atlantic, The Telegraph, and Business Insider.

### Decode and Conquer

*Decode and Conquer* (first published 2013) was the first book on preparing for the PM interview, and it created much of the shared vocabulary candidates still use. It introduced three of Lin's signature frameworks:

- **CIRCLES Method** for product design questions: Comprehend, Identify, Report, Cut, List, Evaluate, Summarize.
- **AARM Method** for metrics questions: Acquisition, Activation, Retention, Monetization.
- **DIGS Method** for behavioral questions: Dramatize the situation, Indicate the alternatives, Go through what you did, Summarize the impact. A stronger STAR variant for PM storytelling.

Later editions added more tools: the 4th edition (2022) introduced **GCER** (Goal, Criteria, Evaluation, Recommendation) for trade-off questions and **TROPIC** for diagnosing metric drops, plus guidance on choosing a North Star metric. The 5th edition (May 2025, 528 pages, print only) was rebuilt from scratch for the AI era, with six new playbooks covering AI questions, marketplace thinking, end-to-end experience design, and techniques for avoiding answers that sound memorized.

His other books include *The System Design Interview*, *Be the Greatest Product Manager Ever*, and *Rise Above the Noise*.

### Learn more

- [lewis-lin.com](https://www.lewis-lin.com/): his site, with the [CIRCLES Method overview](https://www.lewis-lin.com/posts/circles-method-what-each-step-actually-does/), the [2022 CIRCLES diagram](https://www.lewis-lin.com/posts/circles-method-diagram-updated-for-2022/), the [Decode and Conquer sketchnote](https://www.lewis-lin.com/posts/decode-and-conquer-sketchnote-frameworks-you-need-to-know-before-your-next-pm-interview/), and his [2-week PM interview prep plan](https://www.lewis-lin.com/posts/2-week-product-management-interview-prep-plan/).
- [Decode and Conquer](https://www.lewis-lin.com/decode-and-conquer/): the book page, with the [5th edition announcement](https://www.lewis-lin.com/posts/decode-conquer-5th-edition-pm-interview-guide/) and the [4th vs 3rd edition differences](https://www.lewis-lin.com/posts/decode-and-conquer-4ed-vs-3ed/).
- [CIRCLES Method video](https://www.youtube.com/watch?v=sisKNjXqRI8): Lin explains the framework himself.
- [Impact Interview](https://www.impactinterview.com/): his coaching firm.
- [Substack newsletter](https://lewislin.substack.com/): his writing on PM interviews and careers.
- [LinkedIn](https://linkedin.com/in/lewislin) and his [interview with The Clever PM](https://cleverpm.com/2017/03/15/10-questions-lewis-c-lin/).

---

*Sources: [Product School CIRCLES guide](https://productschool.com/blog/skills/circles-framework-guide), [productinterview.com frameworks index](https://productinterview.com/frameworks/), [ideaplan framework comparison](https://www.ideaplan.io/guides/product-management-frameworks-compared), [Amplitude on opportunity solution trees](https://amplitude.com/blog/opportunity-solution-tree), [ideaplan on Working Backwards](https://www.ideaplan.io/frameworks/working-backwards), [Lewis C. Lin's about page](https://www.lewis-lin.com/about/) and [LinkedIn](https://linkedin.com/in/lewislin).*
