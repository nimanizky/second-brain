---
type: mental-model
series: ddd-strategic-design
sequence: 4
tags: [software-engineering, domain-driven-design, payments]
---

# Context mapping: make dependencies and translation explicit

## Idea

Once models have boundaries, map how they work together. For each link, name the upstream provider, downstream consumer, contract, and owner of any translation. The dependency matters more than the choice of protocol.

## Example: contracts around a payment

| Upstream publishes or serves | Downstream depends on it | What crosses, and why |
| --- | --- | --- |
| **Wallet Ledger** | **Payments / Refunds** | A narrow money-movement API. If several teams consume it, the Ledger team can own a versioned gRPC contract and enforce posting rules and idempotency. Consumers don't write its tables. |
| **Risk & Fraud** | **Payments** | An explicit decision (approve/challenge/decline) with a decision reference. Scoring details stay in Risk. |
| **Payments** | **Merchant Settlement** | A published event for an eligible captured payment, with identifiers and amount. Settlement applies its own fees and eligibility rules; it doesn't share the Payments database. |
| **Legacy bank gateway** | **Merchant Settlement** | A downstream **Anti-Corruption Layer (ACL)** translates provider XML, codes, and awkward state conventions into settlement-owned concepts. For instance, “received for processing” must not become “payout completed.” |

When multiple teams consume the Ledger, centralize the **ownership of the contract and money invariants**. Do not centralize every workflow in one service. Agree on compatibility, retries, and error meanings up front.

## Limits

gRPC is one option for synchronous calls, not a DDD requirement. Events can be a better fit when the consumer can act later, but then you must account for duplicates, delays, and reconciliation. Add an ACL when there is a real mismatch in meanings, not merely because the transport is XML.

**Recall:** If a gateway switches from XML to JSON but still conflates “accepted” and “completed,” do you still need the ACL?

## Related

[DDD index](ddd-index.md) · [Bounded contexts](bounded-contexts.md) · [Khononov, ch. 4](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch04.html)
