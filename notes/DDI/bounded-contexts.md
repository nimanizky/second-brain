---
type: mental-model
series: ddd-strategic-design
sequence: 3
tags: [software-engineering, domain-driven-design, payments]
---

# Bounded contexts: give each model a job

## Idea

A bounded context is where a model and its language are valid. Split when the rules, meanings, or ownership diverge, not just because a shared `User` or `Account` struct is getting long.

## Example: four models instead of one universal account

| Context | Owns | Does not need to own |
| --- | --- | --- |
| **Wallet Ledger** | Account ID, available and held balances, debit and credit entries, rules for placing and releasing holds. | Identity documents, merchant display names, or the QRIS workflow. |
| **Payment Orchestration** | The flow from QRIS scan to payment success or failure; sequencing checks and ledger operations by reference. | Balance arithmetic, fraud policy, or payout schedules. |
| **Risk & Fraud** | Risk signals such as behavior and transaction history, score, and approve/challenge/decline decision. | Ledger entries or merchant payouts. |
| **Merchant Settlement** | Merchant settlement schedule, gross and net amounts, fees, adjustments, and payout tracking to the merchant's bank account. | The customer's spendable balance or scan flow. |

**MDR** means **Merchant Discount Rate**: a fee charged to the merchant for processing a payment. In a simplified example, a Rp100,000 eligible payment with a Rp500 processing fee contributes Rp99,500 before other adjustments. The fee is illustrative, not a published QRIS tariff. See [Bank Indonesia's QRIS guidance](https://www.bi.go.id/id/fungsi-utama/sistem-pembayaran/ritel/kanal-layanan/QRIS/default.aspx).

## Limits

A subdomain describes business work; a bounded context is a modeling decision. The two aren't automatically 1:1. Nor does every context need its own deployable service: a modular monolith can preserve these boundaries. The four contexts here illustrate a payment slice, not every capability in the wallet.

**Recall:** If Support asks why a merchant hasn't been paid, which context owns the answer, and which one owns the original payment status?

## Related

[DDD index](ddd-index.md) · [Analyzing business domains](analyzing-business-domains.md) · [Context mapping](context-mapping.md) · [Khononov, ch. 3](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/ch03.html)
