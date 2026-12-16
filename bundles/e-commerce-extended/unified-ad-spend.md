---
title: "Unified Ad Spend"
description: |
  Advertising spend, clicks, impressions and each platform's own conversion claim, from every
  paid platform the business runs —
  Google, Facebook, TikTok, LinkedIn, Microsoft, Reddit and X — brought together on one daily
  grain with a common source, medium and campaign naming. Because it shares that naming with
  the storefront's traffic sources, spend can be set against the sessions and revenue it
  produced instead of being read on its own — Ad Performance does exactly
  that, campaign by campaign.

  Unlike every other Data Mart in this model, this one is defined by **SQL inside the Data Mart
  itself** rather than by a database view — on purpose. Each advertising platform is
  collected by its own connector-based Data Mart, each with a different schema and naming,
  and this query is how those separate Data Marts are unified: seven `SELECT`s over the tables the
  connectors land in, normalised to one grain and `UNION ALL`ed together. Open Data Setup to
  read it — every block is commented with the connector Data Mart it draws from and links
  straight to it, which is the shortest demonstration of how connector data becomes
  reportable with plain SQL.
tags: ["owox"]
type: "OWOX Data Mart"
timestamp: 2026-10-20T08:26:17.000Z
---

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. The calendar date when the advertising activity occurred. |
| `source` | STRING | Source | PK. The name of the advertising platform or network where the traffic originated. FK to [Traffic Sources](./traffic-sources.md) |
| `medium` | STRING | Medium | PK. The marketing channel or payment model used, such as cost-per-click. FK to [Traffic Sources](./traffic-sources.md) |
| `campaign` | STRING | Campaign | PK. The specific marketing campaign name associated with the ad spend. FK to [Traffic Sources](./traffic-sources.md) |
| `spend` | FLOAT | Spend | The total cost of advertising incurred during the specified period. |
| `clicks` | INTEGER | Clicks | The total number of times users clicked on the advertisements. |
| `impressions` | INTEGER | Impressions | The total number of times the advertisements were displayed to users. |
| `platform_conversions` | FLOAT | Platform Conversions | Conversions the ad platform itself claims it drove. Deliberately higher than the store's own order count — platforms count post-view as well as post-click, stitch across devices, and two of them will claim the same purchase. Compare with Orders to size the attribution gap. NULL for X, whose connector reports no conversions. |
| `platform_conversion_value` | FLOAT | Platform Conversion Value | Order value the ad platform attributes to those conversions. NULL for TikTok (its connector reports a conversion count but no value) and for X. |

## Calculated fields

### `platform_roas` · FLOAT · Metric

- **Alias:** Platform ROAS

Revenue the platforms claim per unit of spend. Spend counts only where a platform reports a value, so TikTok and X do not dilute it. Compare with ROAS in Ad Performance, which divides the store's own revenue.

```sql
SAFE_DIVIDE(SUM(platform_conversion_value), SUM(IF(platform_conversion_value IS NOT NULL, spend, NULL)))
```

### `platform_cpa` · FLOAT · Metric

- **Alias:** Platform CPA

Spend per conversion the platforms claim. Spend counts only where a platform reports conversions, so X is left out.

```sql
SAFE_DIVIDE(SUM(IF(platform_conversions IS NOT NULL, spend, NULL)), SUM(platform_conversions))
```

# Example Questions

- How many sales does each ad platform claim, and how many did the store actually record?
- What is blended and per-channel acquisition cost, and which channels return the most revenue per unit spent?
- How do click-through and cost-per-click compare across platforms week over week?
- Which campaigns are scaling spend without a matching lift in `orders`?

## Joins

- [Traffic Sources](./traffic-sources.md) — `source = source`, `medium = medium`, `campaign = campaign` [N:1] — The channel this spend was bought on; source, medium and campaign together are unique in Traffic Sources.
- [Calendar](./calendar.md) — `date = date` [N:1] — The day the spend ran.
