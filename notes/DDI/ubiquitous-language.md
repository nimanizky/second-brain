---
type: mental-model
series: ddd-strategic-design
sequence: 2
tags: [software-engineering, domain-driven-design, payments]
---

# Ubiquitous language: say what happened to the money

## Idea

Build a shared language with domain experts and use it in conversations, specs, tests, and code. Pronounced roughly **yoo-BIK-wih-tuhs**: used throughout a given context.

## When it helps

Use it when a word like “transaction,” “account,” or “success” leaves people with different expectations. Start with a real scenario and ask what changed, for whom, and when.

## Example: don't name every operation `transfer`

| Term | Meaning in this example |
| --- | --- |
| **Top-up** | Adds funds to the customer's wallet from an external funding source. |
| **Payment** | Pays for a purchase; may be initiated, authorized, captured, or failed depending on the flow. |
| **Disbursement / payout** | Sends money to a beneficiary, such as a merchant's bank account. |
| **Merchant settlement** | Determines what is owed across eligible payments, fees, and adjustments. A payout moves the funds; it needn't happen at the moment that settlement is calculated. |
| **Hold** | Reserves funds temporarily so the customer can't spend them twice. A hold can be posted against or released. |
| **Escrow** | A separate arrangement where funds are held subject to release conditions. A simple balance hold is not automatically escrow. |

Instead of “the transaction succeeded,” say “the payment was captured; merchant payout is pending.” That tells Support what to explain and Engineering which state to inspect.

## Limits

Don't impose one vocabulary across the whole company. Agree on meanings **within** a context. Where contexts use words differently, translate at the boundary and check the wording against real scenarios.

**Recall:** If a paid order is canceled, when would you say “release the hold” rather than “issue a refund”?

## Related

[DDD index](ddd-index.md) · [Bounded contexts](bounded-contexts.md) · [Khononov, ch. 2](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch02.html)
