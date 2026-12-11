---
title: "Cloudflare Analytics"
description: |
  What the OWOX Data Marts Cloudflare Analytics connector loads for one Cloudflare zone and its account: the parts of the GraphQL Analytics API a Free plan exposes, the account's Workers, and how the tables fit together.
  Three kinds of data, and they answer different questions.

  The rollups are exact. [Daily Traffic](./daily-traffic.md) is the zone total per UTC day: requests, page views, unique client IPs, bytes,
  cache and threats. [Hourly Traffic](./hourly-traffic.md) is the same per hour, and five tables split the day:
  [by status](./daily-by-status.md), [by browser](./daily-by-browser.md), [by country](./daily-by-country.md),
  [by IP class](./daily-by-ip-class.md) and [by content type](./daily-by-content-type.md). Each of them joins Daily Traffic on `date`.
  They count people and bots together, across every host of the zone.

  The request-level tables are sampled. [Bot Requests by Page](./bot-requests-by-page.md) holds the requests of bots and AI crawlers to one
  host by hour, page path, user agent, status and Cloudflare's verified-bot category, with no IP addresses. [Security Events](./security-events.md)
  holds what the WAF, the browser integrity check and other rules blocked or challenged, one row per event. Both come from Cloudflare's
  adaptive datasets: where `sample_interval` is above 1, a count is Cloudflare's scaled-up estimate.

  The API reads only a limited window back, set per plan and dataset, so the connector loads every completed UTC day and updates rows
  by key; the tables become the only copy of older history. Each scheduled run reloads the last 3 completed days, and that is safe:
  Cloudflare returns the same sample for recent days, so a reload writes the same rows again. A backfill of a loaded day of a sampled table older than about two weeks is not: Cloudflare samples it
  differently by then, rows of the first load whose keys do not come back stay, and the day is counted twice. Delete its rows first.

  The account tables describe the Workers of one Cloudflare account, not the zone's traffic. [Workers](./workers.md) lists each Worker
  with its zone routes, [Worker Domains](./worker-domains.md) the custom domains attached to them, and [Worker Redirects](./worker-redirects.md)
  the `_redirects` file a Worker serves, as base64 text. Each run replaces them with the current state, so they keep no history.
  They need the connector's AccountId parameter and a token with Account → Workers Scripts → Read.

  The connector is published in OWOX/owox-community-connectors. Install it from there, or take it as the base for your own connector:
  https://github.com/OWOX/owox-community-connectors/tree/main/connectors/cloudflare-analytics

  Definitions below follow its version 1.0.1 at commit 4db32e6a5.
tags: ["owox", "index", "connector", "cloudflare-analytics"]
type: "index"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/tree/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics"
    title: "OWOX community connectors — Cloudflare Analytics connector"
    last_modified: 2026-12-11
---

<!-- OWOX:GENERATED:START — regenerated on export, do not edit inside this block -->

**Authors:** [Ruslan Obolonsky](https://github.com/obolonsky-owox)

| Data Mart | Fields | Last updated | Description |
|-----------|--------|--------------|-------------|
| [Bot Requests by Page](./bot-requests-by-page.md) | 12 | 2026-12-11 | Requests from bots and AI crawlers to one host, seen at Cloudflare's edge: one row per UTC hour, page path, method, user agent, status, content type and verified-bot category, with no IP addresses. |
| [Daily Traffic](./daily-traffic.md) | 9 | 2026-12-11 | The zone's exact daily totals from Cloudflare's daily rollup: requests, page views, unique client IPs, bytes, cached requests and bytes, threats and encrypted requests. |
| [Daily by Browser](./daily-by-browser.md) | 3 | 2026-12-11 | The zone's exact daily page views by browser family, as Cloudflare reads the user agent. |
| [Daily by Content Type](./daily-by-content-type.md) | 4 | 2026-12-11 | The zone's exact daily requests and bytes by response content type: html, md, js, css, images, and empty for redirects. |
| [Daily by Country](./daily-by-country.md) | 5 | 2026-12-11 | The zone's exact daily requests, bytes and threats by client country. |
| [Daily by IP Class](./daily-by-ip-class.md) | 3 | 2026-12-11 | The zone's exact daily requests by Cloudflare's IP class: searchEngine, badHost, tor, allowlist, monitoringService, unknown and others. |
| [Daily by Status](./daily-by-status.md) | 3 | 2026-12-11 | The zone's exact daily requests by HTTP status code, from the daily rollup. |
| [Hourly Traffic](./hourly-traffic.md) | 8 | 2026-12-11 | The zone's exact hourly totals from Cloudflare's hourly rollup: requests, page views, unique client IPs, bytes, cached requests and threats. |
| [Security Events](./security-events.md) | 14 | 2026-12-11 | Requests Cloudflare blocked, challenged or logged under a security rule: WAF managed rules, the browser integrity check, the security level and others. |
| [Worker Domains](./worker-domains.md) | 5 | 2026-12-11 | Custom domains attached to the account's Workers: requests to the hostname are routed to that Worker. |
| [Worker Redirects](./worker-redirects.md) | 4 | 2026-12-11 | The `_redirects` file of the latest version of every Worker that has one: one row per Worker, the whole file as base64 text. |
| [Workers](./workers.md) | 5 | 2026-12-11 | Every Worker in the Cloudflare account, with its zone routes such as www.example.com/*, to tell which host a Worker serves. |

# Example Questions

- Which pages do AI crawlers read most, and which crawlers does Cloudflare verify and which only claim a bot name?
- Did 404s or `security events` grow this month, and from which countries and rules?
- What share of the zone's daily requests is served from cache, and how does it change by hour?

# Explore this model

**[▶ Explore on canvas](https://model.owox.com/?okf=https://github.com/OWOX/models/tree/main/bundles/sources/cloudflare-analytics)**

One click opens this model in a free OWOX canvas you can poke around in — no account needed.

<!-- OWOX:GENERATED:END -->

## Model preview

![Cloudflare Analytics model diagram](../../res/screens/sources/cloudflare-analytics.svg)
