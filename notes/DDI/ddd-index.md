---
type: framework
series: ddd-strategic-design
tags: [software-engineering, domain-driven-design]
---

# Domain-Driven Design: Strategic Design

**Mental model:** Decide what gives the business an edge, agree on what words mean, give each model a boundary, then make the relationships between those models explicit.

| Read | Question to ask |
| --- | --- |
| [Analyzing business domains](analyzing-business-domains.md) | Where should we invest in custom engineering? |
| [Ubiquitous language](ubiquitous-language.md) | What exactly happened to the money? |
| [Bounded contexts](bounded-contexts.md) | Which model owns that fact and its rules? |
| [Context mapping](context-mapping.md) | Who depends on whom, and what crosses the boundary? |

## One QRIS payment, four lenses

Imagine a fictional e-wallet where reliable balances, real-time fraud decisions, and cashback rules are part of the competitive strategy. A customer scans a QRIS code. Payments starts a payment; Risk returns a decision; the Ledger places a hold and then posts or releases it as appropriate. Merchant Settlement uses eligible payment records to calculate what is owed and track payout separately. A successful payment does not, by itself, mean the merchant has already received the funds.

## Query in Obsidian

Enable the built-in **Bases** core plugin if needed. The view below lists notes in this series by their `sequence` property. For new notes, set `series: ddd-strategic-design` and an integer `sequence`; the view includes them without editing a manual query. The links above also work on GitHub.

![[ddd-reading-list.base]]

## Source

Vlad Khononov, [*Learning Domain-Driven Design*, Strategic Design](https://www.oreilly.com/library/view/learning-domain-driven-design/9781098100124/part01.html), O’Reilly, chapters 1–4. The e-wallet is an illustrative example, not a description of a real payment system.
