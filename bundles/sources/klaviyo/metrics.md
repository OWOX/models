---
title: "Metrics"
description: |
  All metrics of the account, one row per metric, such as Placed Order. Use it to find the ID of the conversion metric the performance tables count.
  A snapshot: each run shows the metrics as they are now.
tags: ["owox", "connector", "klaviyo"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json"
    title: "OWOX community connector Klaviyo — Metrics node (`metrics`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://developers.klaviyo.com/en/reference/api_overview"
    title: "Klaviyo API reference"
---

## Connector endpoint

- **Endpoint:** Klaviyo · `metrics`
- **Default destination table:** `klaviyo_metrics`
- **Connector version:** 1.0.1 — [`connectors/klaviyo/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json) at commit [`ec8e59fb0`](https://github.com/OWOX/owox-community-connectors/commit/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. Klaviyo metric ID: the value to enter in Conversion metric ID. |
| `name` | STRING | Name | Metric name, such as Placed Order. |
| `integration_name` | STRING | Integration Name | Name of the integration the metric is associated with. Klaviyo does not document the keys of the integration object, so the value can be empty. |
| `created` | DATETIME | Created | When the metric was created, ISO 8601. |
| `updated` | DATETIME | Updated | When the metric was last updated, ISO 8601. |

# Example Questions

- What is the ID of the Placed Order metric?
- Which integration does each metric come from?
