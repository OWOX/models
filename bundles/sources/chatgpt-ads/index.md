---
title: "ChatGPT Ads"
description: |
  What the OWOX Data Marts ChatGPT Ads connector loads for one ChatGPT Ads ad account from the OpenAI Advertiser API.
  One table, [Campaign Insights](./campaign-insights.md): spend, impressions, clicks and conversions per campaign and day.

  Spend is in the ad account's currency, and the table does not hold the currency, so keep it next to the Data Mart. Days are in the ad account's time zone.
  `campaign_status` is the status at load time, not on the date of the row. Conversions are goal conversions, click-through and view-through,
  counted with the ad account's default attribution policy. The connector loads data per campaign, not per ad group or ad,
  and a window with conversions covers at most 365 days, so load a longer history in parts.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/chatgpt-ads

  Definitions below follow its version 1.0.1 at commit 6ca7ece57.
tags: ["owox", "index", "connector", "chatgpt-ads"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/6ca7ece57e96eb8a941ec7c7ca194f38769a3740/connectors/chatgpt-ads"
    title: "OWOX community connectors — ChatGPT Ads connector"
    last_modified: 2026-12-14
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ievgen Krasovytskyi](https://github.com/ikrasovytskyi)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Campaign Insights](./campaign-insights.md) | 8 | 2026-12-14 | Daily spend, impressions, clicks and conversions per ChatGPT Ads campaign. |

# Example Questions

- How much did each ChatGPT Ads campaign spend per day, and what did a conversion cost?
- Which campaigns have the highest click-through rate this month?
- How do ChatGPT Ads spend and conversions trend week by week?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/chatgpt-ads)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![ChatGPT Ads data model diagram](../../res/screens/sources/chatgpt-ads.svg)
