---
title: "Worker Domains"
description: |
  Custom domains attached to the account's Workers: requests to the hostname are routed to that Worker. One row per hostname and
  environment. A full refresh each run, so a domain that was detached is no longer here.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Worker Domains node (`worker_domains`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/api/resources/workers/subresources/domains/methods/list/"
    title: "Cloudflare API reference — Worker Domains"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `worker_domains`
- **Default destination table:** `cloudflare_worker_domains`
- **Connector version:** 1.0.0 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json) at commit [`861ac00e1`](https://github.com/OWOX/owox-community-connectors/commit/861ac00e1e2294b33d25fa189d593b60670a658c), last changed 2026-12-10
- **Unique keys:** `hostname`, `environment`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `hostname` | STRING | Hostname | PK. Hostname of the custom domain: the zone apex or a subdomain of the zone. |
| `worker` | STRING | Worker | Name of the Worker the domain routes to. FK to [Workers](./workers.md) |
| `environment` | STRING | Environment | PK. Worker environment the domain is attached to; Cloudflare marks this field deprecated. |
| `zone_name` | STRING | Zone Name | Name of the zone that contains the hostname. |
| `enabled` | BOOLEAN | Enabled | Whether the custom domain is enabled. |

# Example Questions

- Which hostnames does each `Worker` answer on, and in which zone?
- Are any custom domains attached but disabled?

## Joins

- [Workers](./workers.md) — `worker = worker` [N:1] — The Worker the custom domain routes to.
