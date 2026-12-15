---
title: "Flows"
description: |
  All flows of the account, one row per flow, with its status and what triggers it.
  A snapshot: each run shows the flows as they are now.
tags: ["owox", "connector", "klaviyo"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json"
    title: "OWOX community connector Klaviyo — Flows node (`flows`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://developers.klaviyo.com/en/reference/api_overview"
    title: "Klaviyo API reference"
---

## Connector endpoint

- **Endpoint:** Klaviyo · `flows`
- **Default destination table:** `klaviyo_flows`
- **Connector version:** 1.0.1 — [`connectors/klaviyo/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json) at commit [`ec8e59fb0`](https://github.com/OWOX/owox-community-connectors/commit/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. Klaviyo flow ID. |
| `name` | STRING | Name | Flow name. |
| `status` | STRING | Status | Flow status at load time, as Klaviyo returns it. |
| `archived` | BOOLEAN | Archived | True when the flow is archived. |
| `trigger_type` | STRING | Trigger Type | What starts the flow: Added to List, Date Based, Low Inventory, Metric, Price Drop or Unconfigured. |
| `created` | DATETIME | Created | When the flow was created, ISO 8601 with a UTC offset. |
| `updated` | DATETIME | Updated | When the flow was last updated, ISO 8601 with a UTC offset. |

# Example Questions

- Which flows are live, and what starts each of them?
- Which flows were archived, and when were they last updated?
