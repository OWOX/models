---
title: "Partner Costs Daily"
description: |
  Cost and results per media partner and day from the Performance by Media Partner report: impressions, clicks, calls, actions, revenue and costs.
  One row is one media partner on one day; the total cost is the action, click, CPC and other costs together, in the program's currency.
tags: ["owox", "connector", "impact-com"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/0d727e1dda200d7bc271b26b5a3b2620556110e2/connectors/impact-com/manifest.json"
    title: "OWOX community connector Impact.com — Partner Costs Daily node (`partner_costs_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://integrations.impact.com/brand-api-reference"
    title: "Impact Brand API reference"
---

## Connector endpoint

- **Endpoint:** Impact.com · `partner_costs_daily`
- **Default destination table:** `impact_partner_costs_daily`
- **Connector version:** 1.0.1 — [`connectors/impact-com/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/0d727e1dda200d7bc271b26b5a3b2620556110e2/connectors/impact-com/manifest.json) at commit [`0d727e1dd`](https://github.com/OWOX/owox-community-connectors/commit/0d727e1dda200d7bc271b26b5a3b2620556110e2), last changed 2026-12-14
- **Unique keys:** `date`, `media`
- **Time series:** yes, one row per key per `date`; each run reloads the last ReimportLookbackWindow days

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. The day of the report. |
| `media` | STRING | Media Partner | PK. The media partner. |
| `program_id` | STRING | Program ID | The program (campaign) the row belongs to. |
| `impressions` | INTEGER | Impressions | Impressions, the Impressions column of the report. |
| `clicks` | INTEGER | Clicks | Clicks, the Clicks column of the report. |
| `calls` | INTEGER | Calls | Calls, the Calls column of the report. |
| `actions` | INTEGER | Actions | Conversions. |
| `revenue` | FLOAT | Revenue | Revenue of the conversions. |
| `cpc` | FLOAT | CPC | Cost per click, the CPC column of the report, in the program's currency. |
| `cpc_cost` | FLOAT | CPC Cost | The CPCCost column of the report, in the program's currency; one of the four parts of total_cost. |
| `click_cost` | FLOAT | Click Cost | The ClickCost column of the report, in the program's currency; one of the four parts of total_cost. |
| `action_cost` | FLOAT | Action Cost | Commission paid to the partner for conversions. |
| `other_cost` | FLOAT | Other Cost | Other payouts, such as bonuses and direct payments. |
| `total_cost` | FLOAT | Total Cost | All costs of the partner. |

# Example Questions

- Which media partners had the highest total cost per action last month?
- How much commission did each partner earn compared with the revenue it brought?
- How did clicks and actions per partner change week by week?
