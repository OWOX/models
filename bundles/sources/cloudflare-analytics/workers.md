---
title: "Workers"
description: |
  Every Worker in the Cloudflare account, with its zone routes such as www.example.com/*, to tell which host a Worker serves.
  One row per Worker. A full refresh each run: the table is the account as it is now, with no history of removed Workers.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Workers node (`workers`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/api/resources/workers/subresources/scripts/methods/list/"
    title: "Cloudflare API reference — Workers"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `workers`
- **Default destination table:** `cloudflare_workers`
- **Connector version:** 1.0.0 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/861ac00e1e2294b33d25fa189d593b60670a658c/connectors/cloudflare-analytics/manifest.json) at commit [`861ac00e1`](https://github.com/OWOX/owox-community-connectors/commit/861ac00e1e2294b33d25fa189d593b60670a658c), last changed 2026-12-10
- **Unique keys:** `worker`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `worker` | STRING | Worker | PK. Worker name, as the Cloudflare API identifies the script. |
| `routes` | STRING | Routes | Zone routes as JSON: [{pattern, script}]. Empty when the Worker is reached only through custom domains or other Workers. Stored as a JSON string. |
| `has_assets` | BOOLEAN | Has Assets | The Worker serves static assets; only such a Worker can have a _redirects file. |
| `created_on` | DATETIME | Created On | When the Worker was created (UTC). |
| `modified_on` | DATETIME | Modified On | When the Worker was last deployed (UTC). |

# Example Questions

- Which Workers serve which hosts of the zone, and when was each last deployed?
- Which Workers serve static assets and can therefore carry a _redirects file?
