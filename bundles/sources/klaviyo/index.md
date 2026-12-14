---
title: "Klaviyo"
description: |
  What the OWOX Data Marts Klaviyo connector loads for one Klaviyo account, and how the tables fit together.
  Three list tables describe the account as it is now: [Campaigns](./campaigns.md) of the chosen channel, [Flows](./flows.md),
  and [Metrics](./metrics.md), where you find the ID of the conversion metric, usually Placed Order.
  Two performance tables come from the Reporting API, one request per day: [Campaign Performance Daily](./campaign-performance-daily.md)
  is one message of one campaign on one day and joins Campaigns on `campaign_id`, and [Flow Performance Daily](./flow-performance-daily.md)
  is one message of one flow on one day and joins Flows on `flow_id`.

  Conversions and conversion value count only the metric set in the ConversionMetricId parameter. Opens, clicks and conversions keep arriving for days after a send
  and count toward the day of the send, so each run reloads the last ReimportLookbackWindow days, 7 by default. Rates are fractions from 0 to 1 for one day:
  for a longer period, divide the sums of the counts instead of averaging the rates. Campaigns lists one channel per Data Mart,
  and the list tables are snapshots, not the state on a past day. The Reporting API allows two requests a minute, so a long backfill takes time.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/klaviyo

  Definitions below follow its version 1.0.1 at commit 9b5f7487b.
tags: ["owox", "index", "connector", "klaviyo"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/9b5f7487bfb61684f41b34e0aa9de642763d0e0c/connectors/klaviyo"
    title: "OWOX community connectors — Klaviyo connector"
    last_modified: 2026-12-14
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Campaign Performance Daily](./campaign-performance-daily.md) | 19 | 2026-12-14 | Daily performance of campaign messages from the Klaviyo Reporting API: recipients, deliveries, bounces, opens, clicks, unsubscribes, spam complaints, conversions and conversion value. |
| [Campaigns](./campaigns.md) | 9 | 2026-12-14 | Campaigns of the chosen channel (email, SMS or mobile push), one row per campaign, with its status, send strategy and send time. |
| [Flow Performance Daily](./flow-performance-daily.md) | 19 | 2026-12-14 | Daily performance of flow messages from the Klaviyo Reporting API: recipients, deliveries, bounces, opens, clicks, unsubscribes, spam complaints, conversions and conversion value. |
| [Flows](./flows.md) | 7 | 2026-12-14 | All flows of the account, one row per flow, with its status and what triggers it. |
| [Metrics](./metrics.md) | 5 | 2026-12-14 | All metrics of the account, one row per metric, such as Placed Order. |

# Example Questions

- Which campaigns brought the most conversion value per recipient last month?
- How do flows compare with campaigns on conversions and unsubscribes?
- Which flow messages lose the most recipients to bounces and spam complaints?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/klaviyo)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Klaviyo data model diagram](../../res/screens/sources/klaviyo.svg)
