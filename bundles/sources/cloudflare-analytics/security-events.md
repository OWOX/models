---
title: "Security Events"
description: |
  Requests Cloudflare blocked, challenged or logged under a security rule: WAF managed rules, the browser integrity check, the security
  level and others. One row per event, keyed by its Ray ID, with the rule, action, host, path, user agent and country; client IPs are not
  loaded. From the adaptive dataset, so `sample_interval` above 1 means one row stands for several events.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Security Events node (`security_events`)"
    last_modified: 2026-12-11
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/analytics/graphql-api/"
    title: "Cloudflare API reference — Security Events"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `security_events`
- **Default destination table:** `cloudflare_security_events`
- **Connector version:** 1.0.1 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json) at commit [`4db32e6a5`](https://github.com/OWOX/owox-community-connectors/commit/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7), last changed 2026-12-11
- **Unique keys:** `ray_name`
- **Time series:** yes, one row per key per `date`

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | UTC day the row counts. FK to [Daily by Country](./daily-by-country.md) |
| `event_time` | DATETIME | Event Time | Time of the event (UTC). |
| `ray_name` | STRING | Ray ID | PK. Cloudflare Ray ID of the request. |
| `action` | STRING | Action | What Cloudflare did with the request, e.g. block, managed_challenge, js_challenge or log. |
| `source` | STRING | Source | Which Cloudflare security feature acted, e.g. firewallManaged (WAF managed rules), bic (browser integrity check), securitylevel. |
| `rule_id` | STRING | Rule ID | ID of the rule that fired; read it together with source. |
| `description` | STRING | Description | Cloudflare's description of the rule that fired. |
| `host` | STRING | Host | Host name the request was sent to. |
| `path` | STRING | Path | Request path without the query string. |
| `method` | STRING | Method | HTTP method of the request. |
| `user_agent` | STRING | User Agent | User agent string the client sent. |
| `country` | STRING | Country | Client country as Cloudflare reports it: a two-letter code; XX when unknown. FK to [Daily by Country](./daily-by-country.md) |
| `status` | INTEGER | Status | HTTP status Cloudflare returned. |
| `sample_interval` | FLOAT | Sample Interval | Cloudflare adaptive sampling: 1 = every event is a row; above 1, one row stands for that many events. |

# Example Questions

- Which rules block the most requests, and on which paths?
- Which countries do blocked requests come from, against all their traffic that day?
- Are challenges hitting real user agents on normal pages?

## Joins

- [Daily by Country](./daily-by-country.md) — `date = date` AND `country = country` [N:1] — All of the zone's traffic from the same country that day.
  - [Event Day Totals](./daily-traffic.md) — The whole zone's exact totals for the day of the event, all countries together.
