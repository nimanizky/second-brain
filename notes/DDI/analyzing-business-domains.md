---
type: mental-model
series: ddd-strategic-design
sequence: 1
tags: [software-engineering, domain-driven-design, payments]
---

# Analyzing business domains: invest where you differentiate

## Idea

Classify a **business capability**, not a service or library. Ask: *If everyone bought the same off-the-shelf solution for this, what edge would we lose?*

## When it helps

Use this when deciding what deserves custom modeling and engineering, where a simple workflow is enough, and what you can buy or integrate.

## Example: a fictional e-wallet

| Subdomain | Decision rule | In this business |
| --- | --- | --- |
| **Core** | A capability that helps the business win; invest in the rules that create the edge. | Wallet ledger and balance behavior, real-time fraud detection and risk scoring, and a cashback rule engine. The premise is that each has differentiated behavior here. |
| **Supporting** | Needed to run the business, but not what makes customers choose it. Keep it as simple as the business allows. | Merchant onboarding and routine transaction support, such as tracing a payment for customer service. |
| **Generic** | A widely solved problem. Adopt standard solutions when they meet the requirements. | Standard identity/authentication (OTP, OAuth-based integrations), push delivery, and commodity bank connectivity through a gateway. OTP and OAuth are mechanisms, not subdomains by themselves. |

## Limits

Mission-critical is not the same as core. A basic ledger can be generic or supporting in another business; bank connectivity may become core if routing or coverage creates the edge. A commodity gateway also doesn't make your own settlement rules generic. Classification can change as strategy changes.

**Recall:** If competitors can buy the same gateway tomorrow, which rules would still make this wallet worth choosing?

## Related

[DDD index](ddd-index.md) · [Bounded contexts](bounded-contexts.md) · [Khononov, ch. 1](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch01.html)
