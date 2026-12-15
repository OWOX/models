---
title: "Keywords History"
description: |
  Monthly number of organic keywords of one domain by position bucket, all countries: positions 1 to 3, 4 to 10, and 11 or lower.
  One row is one domain in one month.
tags: ["owox", "connector", "ahrefs-site-explorer"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json"
    title: "OWOX community connector Ahrefs Site Explorer — Keywords History node (`keywords_history`)"
    last_modified: 2026-12-10
  - id: "vendor-reference"
    resource: "https://docs.ahrefs.com/api/docs/introduction"
    title: "Ahrefs API v3 Site Explorer reference"
---

## Connector endpoint

- **Endpoint:** Ahrefs Site Explorer · `keywords_history`
- **Default destination table:** `ahrefs_keywords_history`
- **Connector version:** 1.0.0 — [`connectors/ahrefs-site-explorer/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/e5085cb58872d79d194a109104c0591695ef8794/connectors/ahrefs-site-explorer/manifest.json) at commit [`e5085cb58`](https://github.com/OWOX/owox-community-connectors/commit/e5085cb58872d79d194a109104c0591695ef8794), last changed 2026-12-10
- **Unique keys:** `target`, `date`
- **Time series:** yes, one row per key per month (`date` is the first day of the month)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `target` | STRING | Target | PK. The domain this row belongs to. FK to [Metrics History](./metrics-history.md) |
| `date` | DATE | Date | PK. First day of the month. FK to [Metrics History](./metrics-history.md) |
| `top3` | INTEGER | Top 3 | Keywords ranking in positions 1 to 3. |
| `top4_10` | INTEGER | Top 4-10 | Keywords ranking in positions 4 to 10. |
| `top11_plus` | INTEGER | Top 11+ | Keywords ranking in position 11 or lower. |

# Example Questions

- How many keywords of each domain rank in positions 1 to 3 each month?
- Did keywords move from positions 4 to 10 into the top 3 this quarter?

## Joins

- [Metrics History](./metrics-history.md) — `target = target`, `date = date` [1:1] — The same domain and month.
