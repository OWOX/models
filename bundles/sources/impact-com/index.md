---
title: "Impact.com"
description: |
  What the OWOX Data Marts Impact.com connector loads for one impact.com brand program, and how the two tables relate.
  [Partner Costs Daily](./partner-costs-daily.md) is the Performance by Media Partner report: cost and results per media partner and day.
  [Actions](./actions.md) holds one row per action (conversion) with its attribution: when the partner touch happened, how the action was attributed,
  your order and customer IDs, and the payout. `order_id` is the key to your own orders.

  The two tables do not join on a key. Partner Costs Daily keys rows by the partner's name, not an ID, so two partners with the same name share a row,
  and Actions carries a timestamp, not a day. Amounts are in the program's currency; Actions carries a `currency` field and Partner Costs Daily does not.
  Actions change until their locking date: they can be approved, reversed or modified, and the report changes with them,
  so each run reloads the last ReimportLookbackWindow days, 30 by default. One Data Mart loads one program.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/impact-com

  Definitions below follow its version 1.0.1 at commit 0d727e1dd.
tags: ["owox", "index", "connector", "impact-com"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/0d727e1dda200d7bc271b26b5a3b2620556110e2/connectors/impact-com"
    title: "OWOX community connectors — Impact.com connector"
    last_modified: 2026-12-14
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Actions](./actions.md) | 18 | 2026-12-14 | One row per action (conversion) with attribution details: the partner credited with it, when the partner touch happened, how it was attributed, your order and customer IDs, the sale amount and the payout. |
| [Partner Costs Daily](./partner-costs-daily.md) | 14 | 2026-12-14 | Cost and results per media partner and day from the Performance by Media Partner report: impressions, clicks, calls, actions, revenue and costs. |

# Example Questions

- Which media partners cost the most per conversion this month, and how much revenue did they bring?
- How many actions were reversed by partner, and how much payout did that save?
- Which of my orders came through an affiliate partner, and with which promo code?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/impact-com)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Impact.com data model diagram](../../res/screens/sources/impact-com.svg)
