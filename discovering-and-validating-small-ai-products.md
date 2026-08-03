# Playbook: Find and Validate Small AI Products

Use this guide to turn a customer problem into a small paid product. Then use the evidence
from that product to improve the next build. This guide is for a two-week personal
software-factory cycle. It is not a method to predict a large market from online research.

**Sources this synthesizes**
- Y Combinator — [Eric Migicovsky: How to Talk to Users](https://www.youtube.com/watch?v=MT4Ig2uqjTc)
- Paul Graham / Y Combinator — [Do Things That Don't Scale](https://www.paulgraham.com/ds.html)
- Stripe — [How to validate a startup idea before launching](https://stripe.com/resources/more/best-business-startup-ideas-spaces-to-consider-and-how-to-choose-one)
- Anthropic — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- NIST — [AI Risk Management Framework Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/)
- Reddit — [User Agreement](https://redditinc.com/policies/user-agreement)
- Reddit — [Data API Terms](https://redditinc.com/policies/data-api-terms)
- ASD STEMG — [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/)

Sources and mutable policy links were reviewed on 3 August 2026. Recheck current platform
terms before automated collection.

> **Governing principle:** find one person with a recurring problem, deliver a useful outcome
> manually, and ask them to pay before automating the workflow.

**Companion playbooks:** use [Building AI Agents](building-ai-agents.md) to choose the
smallest suitable agent architecture and [Building Reliable Agents](building-reliable-agents.md)
before an agent uses customer data or performs actions that are difficult to undo.

---

## 0. The lifecycle in one screen

```text
problem reports -> problem evidence -> customer conversations -> paid manual pilot
      ^                                                       |
      |                                                       v
 retrospective <- usage + payment <- deployed narrow product <- automate observed work
```

1. Search for repeated, costly behaviour — not fashionable solution categories.
2. Separate independent evidence from promotion, copied claims, and possible future behaviour.
3. Validate the problem and offer with reachable customers.
4. Deliver the result manually before building the automation.
5. Use an agent only for steps that genuinely require judgement or adaptation.
6. Ship one narrow, observable and reversible production path.
7. Continue, change direction, or stop based on behaviour and payment evidence.

The objective of the first cycle is **one paid, useful outcome**, not product-market fit.

---

## Start a cycle

1. Choose one customer group that you can contact during the next seven days.
2. Create a private Agent Vault project packet for the experiment.
3. Record the customer group, 14-day deadline, rejection conditions, evidence ledger, and
   next action in the packet.
4. Gather the first ten independent signals. Do not choose a solution yet.

Stop before research if you cannot name a reachable customer group. Broad internet browsing
without customer access produces an idea list, not a viable experiment.

---

## 1. Keep evidence states separate

Every claim about the opportunity must carry one of these states:

| State | Meaning | Example |
|---|---|---|
| **Signal** | Someone described a problem | A forum post describes a problem with weekly reports |
| **Hypothesis** | Our interpretation of the signal | Agencies might pay to automate client updates |
| **Confirmed** | A target customer described a recent real occurrence | An owner explains last Friday's two-hour update process |
| **Demonstrated** | The customer used the proposed outcome | They approved and sent a manually produced update |
| **Paid** | Money or a binding paid-pilot commitment changed hands | They paid for the next four updates |
| **Retained** | They returned or renewed because the result remained useful | They paid for the following month |

Do not describe a signal as validation. A waiting-list signup is not payment. One successful
demonstration is not retention.

---

## 2. Keep ownership clear

```text
playbooks repo       -> source-backed guidance: what to do and why
Personal Agent Kit   -> reusable executable skills, workflows, templates, and gates
Agent Vault          -> private current hypothesis, conversations, and next action
knowledge base       -> generalized, sourced learning
product repository   -> product code, tests, architecture, deployment, and runbooks
```

Promote learning deliberately:

- A project fact or customer note stays in its Vault packet or private project space.
- A reusable sourced lesson belongs in the knowledge base or this playbook.
- A procedure repeated across projects may become a kit skill.
- A deterministic repeated operation becomes a script, hook, template, or CI gate.
- Product-specific operational knowledge remains with the product.

Never put customer identities, private interviews, credentials, or raw personal data in the
public kit or playbook repository.

---

## 3. Discover pain without manufacturing demand

### Search for behaviour, not ideas

Good searches reveal work people already perform:

- "every week I have to..."
- "I keep forgetting to..."
- "we use a spreadsheet because..."
- "I pay someone to..."
- "the most difficult part of my job is..."
- "how do you handle..."
- negative reviews describing a failed workflow or missing capability

Use multiple source types: customer conversations, support communities, GitHub issues,
product reviews, professional forums, Hacker News, permitted APIs/feeds, YouTube, and manual
sampling of social communities.

### Respect source access and user data

Before automated collection:

- check the site's current terms, API rules, robots policy, and applicable privacy duties;
- prefer an official API, feed, export, or manual sample;
- do not assume a paid scraper grants rights to collect or commercially reuse content;
- collect the minimum needed: URL, date, paraphrased pain, and short supporting excerpt;
- avoid retaining usernames or building profiles when the person is not the research subject;
- record removals and delete source content that is no longer needed.

As of 3 August 2026, Reddit's User Agreement prohibits scraping without Reddit's prior
written consent. Reddit also applies separate terms to its Data API. Treat Reddit as a
manual or separately authorized source rather than a default bulk-ingestion feed. Recheck
both policies before collection; this playbook does not provide legal advice.

### Problem-evidence ledger

| Field | Record |
|---|---|
| Source and date | URL, timestamp, publication date, and access date |
| Customer role | The role that experiences the problem — no unnecessary identity |
| Recent occurrence | What happened the last time? |
| Current workaround | Person, tool, spreadsheet, copying, avoidance |
| Frequency | Per day, week, customer, project, or transaction |
| Consequence | Lost time, delayed revenue, errors, risk, frustration |
| Existing spend | Money or staff time already allocated |
| Product relationship | Independent user, vendor, affiliate, unknown |
| Evidence state | Signal, confirmed, demonstrated, paid, retained |
| Confidence | Weak, moderate, strong — with reason |

### Promotion filter

Do not discard commercial content automatically; classify it correctly.

| Indicator | Treatment |
|---|---|
| Exact product link, discount, referral, or "DM me" | Label likely promotion |
| Author appears to build or sell the solution | Vendor hypothesis, not customer evidence |
| Unsupported savings or conversion claim | Unverified until independently reproduced |
| Same product repeated across accounts or threads | Possible coordinated promotion |
| Concrete recent event and workaround without a pitch | Stronger pain evidence |
| Similar problems across unrelated source types | Stronger evidence |

A vendor post can identify a competitor or hypothesis. Do not count it as independent
customer evidence unless a customer gives the same evidence independently.

---

## 4. Turn signals into a problem brief

Cluster signals by the job the customer is trying to complete, not by the words they use.

```text
"write weekly report" --+
"summarise GitHub work" -+-> keep a client confidently informed
"send project update" ---+
```

For each candidate, write:

```text
Customer: <specific reachable role>
Recurring situation: <when the problem occurs>
Current behaviour: <what they do today>
Cost/consequence: <time, money, delay, error, or risk>
Desired outcome: <observable result, not a feature>
Evidence for it: <sources and conversations>
Rejection condition: <evidence that will cause us to stop>
```

Use these default evidence limits for a two-week experiment:

- at least 10 independent signals;
- at least three source types;
- at least five conversations with reachable target customers;
- at least one paid pilot before substantial automation.

These are default limits, not laws. Record the reason for a different limit. Do not reduce
the limit after you get weak results.

---

## 5. Talk to customers about the past

Do not lead with the solution. Ask for facts about a recent real occurrence:

1. "Tell me about the last time this happened."
2. "What triggered it?"
3. "Walk me through what you did."
4. "Which part consumed the most time or caused the most risk?"
5. "What have you tried already?"
6. "Who owns this problem and who can approve spend?"
7. "What happens if you do nothing?"
8. "What does the current workaround cost?"

Weak questions invite politeness:

- "Would you use an AI agent that...?"
- "Do you think this is a good idea?"
- "What would you pay for this possible product?"

Finish by asking for a concrete next action: provide a real example, introduce the owner,
schedule a pilot, or pay. Compliments and feature suggestions are not commitment.

---

## 6. Select a bet with gates, not enthusiasm

A problem progresses only when all gates pass:

| Gate | Required evidence |
|---|---|
| **Pain** | Recent repeated examples with a meaningful consequence |
| **Access** | You can reach and support the customer directly |
| **Existing behaviour** | They already spend time, money, or attention on a workaround |
| **Outcome** | Success is observable by the customer |
| **Payment** | A plausible buyer can authorize a small paid pilot |
| **Two-week scope** | One end-to-end path can be delivered safely |
| **Distribution** | A credible route exists to the next ten similar customers |
| **Risk** | Data and action risks can be constrained or reviewed |

Prefer a smaller problem with reachable buyers over a larger theoretical market.

---

## 7. Sell and deliver the manual pilot first

Offer an outcome, not an autonomous platform:

```text
For <customer>, when <situation>, we produce <measurable result>
within <time>, for <price>, with <human review/guarantee>.
```

The first implementation may be an email address, form, spreadsheet, payment link, and an
agent run manually behind the scenes. That is a valid product experiment.

For the pilot, specify:

- inputs the customer supplies;
- expected output and delivery time;
- what a person reviews;
- data retained and deleted;
- price and payment timing;
- support boundary;
- success measure;
- end date and renewal decision.

Do the work manually until you can see the repeated steps and unusual cases. Do not automate
a process that you have not observed.

---

## 8. Decide where an agent belongs

```text
fixed predictable step ----------> ordinary code
messy input or judgement --------> constrained model/agent
external action that is difficult to undo -> fixed policy + human approval
```

Use the lowest tier that works:

| Tier | Use when |
|---|---|
| Deterministic automation | Rules and outputs can be specified completely |
| Single model call | One bounded transformation handles the uncertainty |
| Model workflow | Multiple known stages need model judgement |
| Agent | You cannot specify the path in advance and the system must select its tools |

An agent is justified only when better task performance offsets its additional latency,
cost, failure modes, and security surface. Keep the surrounding workflow deterministic.

Use this safe product shape by default:

```text
input -> validate -> agent judgement -> validate output -> human approval -> side effect
                            |
                            +-> trace, cost, errors, evaluation result
```

---

## 9. Build the smallest paid product

Constrain the first product to:

- one specific customer;
- one recurring job;
- one primary input path;
- one reviewable output;
- one payment path;
- one support channel;
- one deployment environment.

Before coding, capture acceptance examples from the manual pilot. They become tests and
agent evaluations. Build the image once, deploy the same artifact, and keep rollback simple.

### Minimum before a paid customer relies on it

- [ ] Authentication and authorization appropriate to the data
- [ ] Tenant separation if more than one customer is present
- [ ] Secrets outside source control
- [ ] Input and output validation
- [ ] Human approval for external actions and actions that are difficult to undo
- [ ] Structured application and agent telemetry with sensitive content off by default
- [ ] Cost, rate, timeout, and iteration limits
- [ ] Focused tests plus an end-to-end happy path and failure path
- [ ] Evaluation cases derived from real pilot examples
- [ ] Error recovery, retry safety, and rollback
- [ ] Data-retention and deletion behaviour
- [ ] Clear privacy, terms, support, and refund expectations appropriate to the product
- [ ] Payment path tested with a real low-value transaction
- [ ] Operator runbook: detect, diagnose, recover, contact customer

Do not call a demo "production" merely because it has a public URL.

---

## 10. Two-week execution loop

| Days | Work | Gate to continue |
|---|---|---|
| 1–2 | Gather signals, classify promotion, create three problem briefs | Evidence thresholds met |
| 3–4 | Customer conversations, test outcome and price | One customer accepts paid pilot |
| 5–7 | Deliver the result manually | Customer uses and approves the result |
| 8–10 | Automate repeated steps and add minimum controls | Real examples pass tests and evaluations |
| 11–12 | Deploy and onboard the pilot customer | End-to-end paid path works |
| 13–14 | Observe, support, ask for renewal/referral, retrospect | Continue/change/stop decision |

Do not compensate for a failed commercial gate with additional engineering.

---

## 11. Stop, change direction, or continue

Define rejection criteria before the experiment starts.

### Stop

- No repeated problem after diverse evidence gathering.
- Target customers will discuss it but will not provide real examples or introductions.
- Nobody with authority accepts a paid pilot.
- The solution requires permissions, integrations, or risk disproportionate to the price.
- The agent adds cost and unreliability without improving the outcome.

### Change direction

- The problem is real but a different customer role owns the budget.
- Customers pay for the outcome but reject the proposed delivery mechanism.
- One step repeatedly creates most of the value; narrow to it.
- Customers use the pilot but require a different frequency or workflow.

### Continue

- The customer pays, uses the result, and asks to repeat it.
- The same problem appears in adjacent reachable customers.
- Delivery time and model/tool costs allow a healthy margin.
- Failures are observable, recoverable, and declining.

---

## 12. Close every cycle with factory learning

```text
product result -> retrospective -> route the lesson
                                      |
       +------------------------------+-----------------------------+
       |                |                 |              |           |
   product repo     Agent Vault           KB          playbook    Agent Kit
   product truth    current state     sourced lesson   practice   automation
```

Record:

- Which evidence predicted real payment?
- Which sources produced promotional noise?
- What did customers do that contradicted what they said?
- Which manual step repeated enough to automate?
- Which agent failure needs an evaluation, guard, or deterministic tool?
- Which instruction was project-specific versus reusable?
- Did the customer renew, refer, or stop — and why?

Update this playbook only when evidence changes the general practice. Update a kit skill only
when a repeated procedure has been exercised across projects. Do not turn every experiment
into permanent factory machinery.

---

## 13. First-cycle artifacts

- [ ] Problem-evidence ledger with source and promotion labels
- [ ] Three problem briefs with rejection conditions
- [ ] Interview notes stored privately and minimally
- [ ] Selected opportunity gate decision
- [ ] Written paid-pilot offer
- [ ] Manual-pilot delivery record and customer result
- [ ] Product specification with real acceptance examples
- [ ] Agent/workflow boundary diagram
- [ ] Production and operator checklist
- [ ] Payment evidence
- [ ] Two-week retrospective and continue/change/stop decision
