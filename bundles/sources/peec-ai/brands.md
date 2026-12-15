---
title: "Brands"
description: |
  Brands tracked in the project: your own brand and its competitors, one row per brand, with their aliases and domains.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — Brands node (`brands`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `brands`
- **Default destination table:** `peec_brands`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json) at commit [`84cedebca`](https://github.com/OWOX/owox-community-connectors/commit/84cedebca021012c4963dfc198c5b374b6342998), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. Peec AI brand ID; the ID of your own brand goes into Own brand ID. |
| `name` | STRING | Name | Brand name. |
| `is_own` | BOOLEAN | Is Own Brand | True for your own brand. |
| `aliases` | STRING | Aliases | Brand aliases. Stored as a JSON string. |
| `domains` | STRING | Domains | Domains of the brand. Stored as a JSON string. |

# Example Questions

- Which competitors does the project track, and under which domains?
- What is the ID of my own brand?
