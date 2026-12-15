---
title: "Metrics History"
description: |
  Monthly estimated organic traffic and traffic cost of one domain, all countries.
  One row is one domain in one month. Each run returns all months since HistoryFrom and updates rows by target and date.
tags: ["owox", "connector", "ahrefs-site-explorer"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json"
    title: "OWOX community connector Ahrefs Site Explorer — Metrics History node (`metrics_history`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://docs.ahrefs.com/api/docs/introduction"
    title: "Ahrefs API v3 Site Explorer reference"
---

## Connector endpoint

- **Endpoint:** Ahrefs Site Explorer · `metrics_history`
- **Default destination table:** `ahrefs_metrics_history`
- **Connector version:** 1.0.0 — [`connectors/ahrefs-site-explorer/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json) at commit [`e5085cb58`](https://github.com/OWOX/owox-community-connectors/commit/e5085cb58872d79d194a109104c0591695ef8794), last changed 2026-12-10
- **Unique keys:** `target`, `date`
- **Time series:** yes, one row per key per month (`date` is the first day of the month)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `target` | STRING | Target | PK. The domain this row belongs to. |
| `date` | DATE | Date | PK. First day of the month. |
| `org_traffic` | INTEGER | Organic Traffic | Estimated monthly organic visits. |
| `org_cost` | FLOAT | Organic Traffic Cost | Estimated cost of the organic traffic, in USD cents. |

# Example Questions

- How did the estimated organic visits of each domain change month by month?
- Which domain has the highest estimated organic traffic cost this year?
