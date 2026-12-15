---
title: "Projects"
description: |
  Projects of the Peec AI company, one row per project. Use the ID as the Project ID parameter.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — Projects node (`projects`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `projects`
- **Default destination table:** `peec_projects`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json) at commit [`84cedebca`](https://github.com/OWOX/owox-community-connectors/commit/84cedebca021012c4963dfc198c5b374b6342998), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. Peec AI project ID: the value to enter in Project ID. |
| `name` | STRING | Name | Project name. |

# Example Questions

- Which projects does the company have, and what is the ID of each?
