---
title: "Daily by Content Type"
description: |
  The zone's exact daily requests and bytes by response content type: html, md, js, css, images, and empty for redirects. One row per UTC
  day and content type.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Daily by Content Type node (`daily_by_content_type`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/analytics/graphql-api/"
    title: "Cloudflare API reference — Daily by Content Type"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `daily_by_content_type`
- **Default destination table:** `cloudflare_daily_by_content_type`
- **Connector version:** 1.0.0 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json) at commit [`861ac00e1`](https://github.com/OWOX/owox-community-connectors/commit/861ac00e1e2294b33d25fa189d593b60670a658c), last changed 2026-12-10
- **Unique keys:** `date`, `content_type`
- **Time series:** yes, one row per key per `date`

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. UTC day the row counts. FK to [Daily Traffic](./daily-traffic.md) |
| `content_type` | STRING | Content Type | PK. Content type of the response as Cloudflare names it: html, md, js, css, gif, empty for redirects. |
| `requests` | INTEGER | Requests | Requests Cloudflare served in the row's period and split, people and bots together. |
| `bytes` | INTEGER | Bytes | Bytes Cloudflare sent to clients in the row's period and split. |

# Example Questions

- How many HTML and Markdown pages does the zone serve a day, against assets?
- Which content types carry most of the bytes?

## Joins

- [Daily Traffic](./daily-traffic.md) — `date = date` [N:1] — The day total the content-type split comes from.
