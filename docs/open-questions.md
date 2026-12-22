# Open design questions

Questions that follow from the [quality goals](quality-goals.md). Nothing here is decided. The ideas are starting points from the coding agent, not choices.

Question 1 is a good place to start, because the reliable and secure scenarios both depend on it.

## Reliable

**1. How does the wallet keep a budget correct when many agents buy at once?**
Idea: check the budget and book the purchase in one PostgreSQL transaction.
To find out: purchases from one fleet then queue up for the same budget. Is that fast enough at peak load?

**2. What happens when an agent sends the same purchase twice, for example after a timeout?**
Idea: every purchase request carries a unique ID, and the wallet books each ID only once.

**3. What happens to a purchase that was in progress when the server crashed?**
No idea yet. It matters most when the merchant has already accepted the purchase but the wallet hasn't recorded it.

## Secure

**4. How does an agent prove who it is?**
Idea: each agent gets its own key, which the owner can revoke. The wallet stores only a hash of it.

**5. Where does the wallet check that an agent has been stopped?**
Idea: in the same transaction as the budget, so that no purchase is accepted after a confirmed stop.

**6. How do owners log in?**
No idea yet.

## Maintainable

**7. Where do the rules live, and what does a rule look like in code?**
Idea: one module per rule type behind a small shared interface, with no knowledge of Hono or PostgreSQL. A new rule type is then one new module plus its tests.

## Usable

**8. What does the wallet record so that an owner can understand a purchase later?**
Idea: store the decision together with the rule as it was at that moment, because rules change.

**9. How does the history stay explainable when personal data has to be erased under GDPR?**
Idea: keep personal data separate from the purchase records from the start.
To find out: which data in a purchase counts as personal?
