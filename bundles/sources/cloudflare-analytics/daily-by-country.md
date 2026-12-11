---
title: "Daily by Country"
description: |
  The zone's exact daily requests, bytes and threats by client country. One row per UTC day and country, people and bots together;
  the countries of a day sum to its totals in [Daily Traffic](./daily-traffic.md).
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Daily by Country node (`daily_by_country`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/analytics/graphql-api/"
    title: "Cloudflare API reference — Daily by Country"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `daily_by_country`
- **Default destination table:** `cloudflare_daily_by_country`
- **Connector version:** 1.0.0 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json) at commit [`861ac00e1`](https://github.com/OWOX/owox-community-connectors/commit/861ac00e1e2294b33d25fa189d593b60670a658c), last changed 2026-12-10
- **Unique keys:** `date`, `country`
- **Time series:** yes, one row per key per `date`

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. UTC day the row counts. FK to [Daily Traffic](./daily-traffic.md) |
| `country` | STRING | Country | PK. Client country as Cloudflare reports it: a two-letter code; XX when unknown. |
| `requests` | INTEGER | Requests | Requests Cloudflare served in the row's period and split, people and bots together. |
| `bytes` | INTEGER | Bytes | Bytes Cloudflare sent to clients in the row's period and split. |
| `threats` | INTEGER | Threats | Requests Cloudflare counted as threats in the row's period and split. |

# Example Questions

- Which countries send the most requests and the most threats?
- Did traffic from one country jump on a given day?

## Joins

- [Daily Traffic](./daily-traffic.md) — `date = date` [N:1] — The day total the country split comes from.
