---
title: "Referring Domains History"
description: |
  Monthly number of live referring domains of one domain, with no quality filter.
  One row is one domain in one month.
tags: ["owox", "connector", "ahrefs-site-explorer"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json"
    title: "OWOX community connector Ahrefs Site Explorer — Referring Domains History node (`refdomains_history`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://docs.ahrefs.com/api/docs/introduction"
    title: "Ahrefs API v3 Site Explorer reference"
---

## Connector endpoint

- **Endpoint:** Ahrefs Site Explorer · `refdomains_history`
- **Default destination table:** `ahrefs_refdomains_history`
- **Connector version:** 1.0.0 — [`connectors/ahrefs-site-explorer/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json) at commit [`e5085cb58`](https://github.com/OWOX/owox-community-connectors/commit/e5085cb58872d79d194a109104c0591695ef8794), last changed 2026-12-10
- **Unique keys:** `target`, `date`
- **Time series:** yes, one row per key per month (`date` is the first day of the month)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `target` | STRING | Target | PK. The domain this row belongs to. FK to [Metrics History](./metrics-history.md) |
| `date` | DATE | Date | PK. First day of the month. FK to [Metrics History](./metrics-history.md) |
| `refdomains` | INTEGER | Referring Domains | Live referring domains in that month. |

# Example Questions

- How did the number of live referring domains of each domain change month by month?
- Which domain gained the most referring domains this year?

## Joins

- [Metrics History](./metrics-history.md) — `target = target`, `date = date` [1:1] — The same domain and month.
