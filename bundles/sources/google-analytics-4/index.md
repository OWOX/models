---
title: "Google Analytics 4"
description: |
  What the OWOX Data Marts Google Analytics 4 connector loads for one GA4 property, and how the two tables fit together.
  [Traffic Sources Daily](./traffic-sources-daily.md) is the acquisition table: sessions, users, engagement, page views, events, key events,
  transactions and revenue per day, default channel group, session source, medium and campaign.
  [Transactions Daily](./transactions-daily.md) holds one row per purchase transaction per day with the same session dimensions and its purchase revenue,
  so `transaction_id` joins the orders in your store or CRM, and its session dimensions join the day's row in Traffic Sources Daily.

  Each run loads day by day, one request per day, with a 1-day lag. `date` is a day in the property's reporting time zone, not UTC,
  and revenue is in the property's currency. `property_id` comes from the PropertyId parameter: one Data Mart loads one property.
  `total_users` counts distinct users within one row, so do not sum it across rows or days. Transactions Daily keeps only purchases that carry a transaction ID,
  and on a large property GA4 can group rare values into an `(other)` row, so its totals may not match your orders one by one.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/google-analytics-4

  Definitions below follow its version 1.0.0 at commit e5085cb58.
tags: ["owox", "index", "connector", "google-analytics-4"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/e5085cb58872d79d194a109104c0591695ef8794/connectors/google-analytics-4"
    title: "OWOX community connectors — Google Analytics 4 connector"
    last_modified: 2026-12-10
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Traffic Sources Daily](./traffic-sources-daily.md) | 16 | 2026-12-14 | Sessions, users, engagement, page views, events, key events, transactions and revenue per day, default channel group, session source, medium and campaign. |
| [Transactions Daily](./transactions-daily.md) | 9 | 2026-12-14 | One row per purchase transaction per day, with the default channel group, session source, medium and campaign of the session it happened in, and its purchase revenue. |

# Example Questions

- Which channel groups and campaigns bring the most sessions, key events and purchase revenue each week?
- Which orders in my store or CRM have a GA4 purchase, and from which source and medium did they come?
- How does the engaged-session share change by channel group from month to month?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/google-analytics-4)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Google Analytics 4 data model diagram](../../res/screens/sources/google-analytics-4.svg)
