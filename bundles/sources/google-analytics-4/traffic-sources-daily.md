---
title: "Traffic Sources Daily"
description: |
  Sessions, users, engagement, page views, events, key events, transactions and revenue per day, default channel group, session source, medium and campaign.
  One row is one channel group, source, medium and campaign on one day of one GA4 property. The acquisition table: which channels and campaigns bring traffic and conversions.
tags: ["owox", "connector", "google-analytics-4"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/google-analytics-4/manifest.json"
    title: "OWOX community connector Google Analytics 4 — Traffic Sources Daily node (`traffic_sources_daily`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/runReport"
    title: "Google Analytics Data API reference"
---

## Connector endpoint

- **Endpoint:** Google Analytics 4 · `traffic_sources_daily`
- **Default destination table:** `ga4_traffic_sources_daily`
- **Connector version:** 1.0.0 — [`connectors/google-analytics-4/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/google-analytics-4/manifest.json) at commit [`e5085cb58`](https://github.com/OWOX/owox-community-connectors/commit/e5085cb58872d79d194a109104c0591695ef8794), last changed 2026-12-10
- **Unique keys:** `property_id`, `date`, `channel_group`, `source`, `medium`, `campaign`
- **Time series:** yes, one row per key per `date`, loaded day by day with a 1-day lag

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `property_id` | STRING | Property ID | PK. GA4 property ID, stamped from the Property ID parameter. |
| `date` | DATE | Date | PK. Day in the property's reporting time zone, stamped from the request window (one request per day). |
| `channel_group` | STRING | Channel Group | PK. Session default channel group: Organic Search, Paid Search, Direct, Referral, Email, Organic Social... |
| `source` | STRING | Source | PK. Session source. |
| `medium` | STRING | Medium | PK. Session medium. |
| `campaign` | STRING | Campaign | PK. Session campaign name; (not set) or (organic) when none. |
| `sessions` | INTEGER | Sessions | Sessions started. |
| `new_users` | INTEGER | New Users | Users who first visited. |
| `key_events` | FLOAT | Key Events | Key events (formerly conversions). |
| `page_views` | INTEGER | Page Views | Page and screen views. |
| `event_count` | INTEGER | Event Count | Events fired, all event names. |
| `total_users` | INTEGER | Total Users | Distinct active users (not additive across rows or days). |
| `transactions` | INTEGER | Transactions | Purchases with a transaction_id. |
| `total_revenue` | FLOAT | Total Revenue | Purchase, ad and subscription revenue in the property currency. |
| `engaged_sessions` | INTEGER | Engaged Sessions | Sessions longer than 10s, with a key event or 2+ page views. |
| `purchase_revenue` | FLOAT | Purchase Revenue | Revenue from purchase events only, property currency. |

# Example Questions

- Which channel groups bring the most sessions and purchase revenue this month?
- Which campaigns have the highest share of engaged sessions?
- How many key events did each source and medium bring last week?
