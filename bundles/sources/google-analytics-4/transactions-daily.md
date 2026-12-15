---
title: "Transactions Daily"
description: |
  One row per purchase transaction per day, with the default channel group, session source, medium and campaign of the session it happened in, and its purchase revenue.
  Only purchases that carry a transaction ID are here. Join `transaction_id` to the orders in your store or CRM.
tags: ["owox", "connector", "google-analytics-4"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/google-analytics-4/manifest.json"
    title: "OWOX community connector Google Analytics 4 — Transactions Daily node (`transactions_daily`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runReport"
    title: "Google Analytics Data API reference"
---

## Connector endpoint

- **Endpoint:** Google Analytics 4 · `transactions_daily`
- **Default destination table:** `ga4_transactions_daily`
- **Connector version:** 1.0.0 — [`connectors/google-analytics-4/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/google-analytics-4/manifest.json) at commit [`e5085cb58`](https://github.com/OWOX/owox-community-connectors/commit/e5085cb58872d79d194a109104c0591695ef8794), last changed 2026-12-10
- **Unique keys:** `property_id`, `date`, `transaction_id`, `channel_group`, `source`, `medium`, `campaign`
- **Time series:** yes, one row per key per `date`, loaded day by day with a 1-day lag

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `property_id` | STRING | Property ID | PK. GA4 property ID, stamped from the Property ID parameter. FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `date` | DATE | Date | PK. Day in the property's reporting time zone, stamped from the request window (one request per day). FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `transaction_id` | STRING | Transaction ID | PK. Transaction ID sent with the purchase event; join key to orders in your store or CRM. |
| `channel_group` | STRING | Channel Group | PK. Session default channel group: Organic Search, Paid Search, Direct, Referral, Email, Organic Social... FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `source` | STRING | Source | PK. Session source. FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `medium` | STRING | Medium | PK. Session medium. FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `campaign` | STRING | Campaign | PK. Session campaign name; (not set) or (organic) when none. FK to [Traffic Sources Daily](./traffic-sources-daily.md) |
| `transactions` | INTEGER | Transactions | Purchases with a transaction_id. |
| `purchase_revenue` | FLOAT | Purchase Revenue | Revenue from purchase events only, property currency. |

# Example Questions

- Which source and medium did each purchase transaction come from?
- How much purchase revenue did each campaign bring by day?

## Joins

- [Traffic Sources Daily](./traffic-sources-daily.md) — `property_id = property_id`, `date = date`, `channel_group = channel_group`, `source = source`, `medium = medium`, `campaign = campaign` [N:1] — The day's traffic row for the channel group, source, medium and campaign of the purchase's session.
