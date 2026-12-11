---
title: "Worker Redirects"
description: |
  The `_redirects` file of the latest version of every Worker that has one: one row per Worker, the whole file as base64 text. Each line of
  the file is one rule: source, destination and status. A full refresh each run, so the table holds the rules the sites answer with now;
  decode the file in SQL with the warehouse's base64 function to read or audit the rules.
tags: ["owox", "connector", "cloudflare-analytics"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json"
    title: "OWOX community connector Cloudflare Analytics — Worker Redirects node (`worker_redirects`)"
    last_modified: 2026-12-11
  - id: "vendor-reference"
    resource: "https://developers.cloudflare.com/workers/static-assets/redirects/"
    title: "Cloudflare API reference — Worker Redirects"
---

## Connector endpoint

- **Endpoint:** Cloudflare Analytics · `worker_redirects`
- **Default destination table:** `cloudflare_worker_redirects`
- **Connector version:** 1.0.1 — [`connectors/cloudflare-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7/connectors/cloudflare-analytics/manifest.json) at commit [`4db32e6a5`](https://github.com/OWOX/owox-community-connectors/commit/4db32e6a521b9569dfa39b48ae8098b4fb49c7e7), last changed 2026-12-11
- **Unique keys:** `worker`, `file_name`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `worker` | STRING | Worker | PK. Name of the Worker whose latest version carries the file. FK to [Workers](./workers.md) |
| `file_name` | STRING | File Name | PK. Always _redirects. |
| `content_type` | STRING | Content Type | Content type Cloudflare stores for the file. |
| `content_base64` | STRING | Content Base64 | The whole _redirects file, base64. One rule per line: source, destination, status. Decode it in SQL with your warehouse's base64 function. |

# Example Questions

- Which redirect rules does each `Worker` serve today?
- Does an old URL that search engines still crawl have a redirect rule?

## Joins

- [Workers](./workers.md) — `worker = worker` [N:1] — The Worker that serves the redirect rules.
