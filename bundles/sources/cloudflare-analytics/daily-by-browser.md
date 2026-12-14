---
title: "Daily by Browser"
description: |
  The zone's exact daily page views by browser family, as Cloudflare reads the user agent. One row per UTC day and browser family.
  Bot families such as BingBot or AppleBot are browser families here too, so this is not a people-only split.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Daily by Browser node (`daily_by_browser`)"
    last_modified: 2026-12-11
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/analytics/graphql-api/"
    title: "Cloudflare API reference — Daily by Browser"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `daily_by_browser`
- **Default destination table:** `cloudflare_daily_by_browser`
- **Connector version:** 1.0.1 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json) at commit [`4db32e6a5`](https://github.com/OWOX/owox-community-connectors/commit/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7), last changed 2026-12-11
- **Unique keys:** `date`, `browser_family`
- **Time series:** yes, one row per key per `date`

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. UTC day the row counts. FK to [Daily Traffic](./daily-traffic.md) |
| `browser_family` | STRING | Browser Family | PK. Browser family Cloudflare derives from the user agent, e.g. Chrome, Safari, BingBot. |
| `page_views` | INTEGER | Page Views | Page views of that browser family that day. |

# Example Questions

- Which browser families bring the most page views?
- How many page views a day come from bot families rather than browsers?

## Joins

- [Daily Traffic](./daily-traffic.md) — `date = date` [N:1] — The day total the browser split comes from.
