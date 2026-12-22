# Quality goals

The four qualities that matter most for the Agent Wallet, each with a target level. They were chosen on 2026-12-22 with the Top-5 Challenger from [LASR](https://www.lasr-reviews.org/), before any application code existed. The reasoning therefore comes from the mission, the expected load and the constraints, not from code.

The goals are set as if real owners trusted the wallet with real money. Only the payments are simulated.

## Mission

1. Your agents buy what they need on their own, through a simple API.
2. No agent ever spends more than you allow, even when a whole fleet buys at the same moment.
3. You set the rules: budgets and what each agent may buy.
4. You can stop any agent at any time, and it takes effect immediately.
5. You can follow every purchase: which agent bought what, when, and under which rule.
6. Only your agents can spend your money, and nobody else sees your data.
7. It handles fleets: 10,000 owners and millions of purchases a day.
8. Your personal data is treated according to GDPR.

**Scope:** the wallet server with its buyer agent API, owner UI and database. The buyer agents themselves and the simulated merchants and payments are out of scope.

## Load and constraints

- **Load:** 10,000 owners with fleets of agents, and a few purchases per agent per day. Assuming 100 agents per fleet and 3 purchases a day each, that is about 3 million purchases a day, or 35 per second on average, with higher peaks.
- **Team:** one developer and a coding agent, no deadline.
- **Hosting:** a server application on one Linux machine in a home network.
- **Regulation:** GDPR applies. PSD2 does not, because payments are simulated.
- **Stack:** TypeScript, Bun, Hono, HTMX for a minimal owner UI, PostgreSQL. Further choices should follow from the quality goals.

## Goals

The wallet must be:

| Goal | Target | What matters most | Why |
|---|---|---|---|
| **Reliable** | 80 | Recoverable, fault tolerant, correct budgets | Losing track of money already spent is the worst failure. With one server, a crash affects every owner. |
| **Secure** | 75 | Authentic, confidential, protected against tampering | Agents spend on their owner's behalf, so a stolen agent key is a direct risk. The wallet also holds personal data. |
| **Maintainable** | 70 | Easy to analyse, modify and extend | The code will keep changing, and the coding agent has to understand it afresh in every session. |
| **Usable** | 50 | Purchases explainable to humans | Agents do most of the work, so the UI is small. Owners still need to see why a purchase was allowed. |

Scale: 0 = no expectations, 25 = low, 50 = usual, 75 = high, 100 = the maximum feasible.

```mermaid
radar-beta
  title Target line
  axis r["Reliable (80)"], s["Secure (75)"], m["Maintainable (70)"], u["Usable (50)"]
  curve t["Target"]{80, 75, 70, 50}
  min 0
  max 100
  ticks 4
```

The rings mark 25, 50, 75 and 100, from the inside out.

## Scenarios

- **Reliable:** When 100 agents of one owner buy at the same moment and the server crashes midway, the wallet is back within 60 seconds, no completed purchase is lost and the budget is not exceeded by a single cent.
- **Secure:** When someone uses a stolen agent key, they can spend at most that agent's remaining budget and see no other agent's data. Once the owner's stop is confirmed, the wallet accepts no further purchase from that agent, not even one.
- **Maintainable:** When a new rule type is needed, such as "only on weekdays", the coding agent adds it with tests in one session, without changing existing rule types.
- **Usable:** When an owner opens a purchase, they understand within 30 seconds, without help, which agent bought what and which rule allowed it.

## Discarded, in order

A discarded quality can still matter. It just doesn't rank among the top goals.

1. **Auditable** lost to maintainable. Being unable to explain a purchase is bad, but not a top priority. Explaining purchases to owners became the focus of usable.
2. **Sustainable** lost to secure. No mission claim depends on it.
3. **Scalable** lost to reliable. Losing track of money is worse than having to turn away new owners.
4. **Compatible** lost to usable. Connecting many providers easily can wait, while a confusing form can lead an owner to set the wrong limit.
5. **Functionally suitable** was dropped at the end to sharpen the focus. Correct budgets are now part of reliable.

Never nominated: safe, portable, performant, operable, cost-efficient.

## Next step

Use these goals to guide architecture and stack choices now, and run a LASR review against this target line once the first version exists. That review is [step 3 of LASR](https://www.lasr-reviews.org/steps/), the risk-based review.
