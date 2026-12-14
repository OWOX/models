---
title: "Hourly Traffic"
description: |
  The zone's exact hourly totals from Cloudflare's hourly rollup: requests, page views, unique client IPs, bytes, cached requests and threats.
  One row per UTC hour, all hosts, people and bots together; not sampled. Unique IPs of different hours do not add up to the day's.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Hourly Traffic node (`hourly_traffic`)"
    last_modified: 2026-12-11
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/analytics/graphql-api/"
    title: "Cloudflare API reference — Hourly Traffic"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `hourly_traffic`
- **Default destination table:** `cloudflare_hourly_traffic`
- **Connector version:** 1.0.1 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json) at commit [`4db32e6a5`](https://github.com/OWOX/owox-community-connectors/commit/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7), last changed 2026-12-11
- **Unique keys:** `hour`
- **Time series:** yes, one row per key per `date`

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | UTC day the row counts. FK to [Daily Traffic](./daily-traffic.md) |
| `hour` | DATETIME | Hour | PK. Start of the UTC hour. |
| `requests` | INTEGER | Requests | Requests Cloudflare served in the row's period and split, people and bots together. |
| `page_views` | INTEGER | Page Views | Cloudflare page views in the row's period: successful HTML responses, bots included. |
| `uniques` | INTEGER | Unique IPs | Unique client IPs in that hour; the same IP in two hours counts in both, so hours do not add up to the day. |
| `bytes` | INTEGER | Bytes | Bytes Cloudflare sent to clients in the row's period and split. |
| `cached_requests` | INTEGER | Cached Requests | Requests Cloudflare served from its cache in the row's period. |
| `threats` | INTEGER | Threats | Requests Cloudflare counted as threats in the row's period and split. |

# Example Questions

- At which hours of the day does traffic peak, and does the cache keep up?
- Which hours had a burst of threats?

## Joins

- [Daily Traffic](./daily-traffic.md) — `date = date` [N:1] — The day the hour belongs to.
