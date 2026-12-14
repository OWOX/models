---
title: "Domains Report Daily"
description: |
  Source domains cited in AI answers, by day and AI model channel: citations, retrievals and the share of chats that retrieved the domain,
  with the domain's classification and the brands mentioned alongside it. One row is one cited domain on one day in one AI model channel.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — Domains Report Daily node (`domains_report_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `domains_report_daily`
- **Default destination table:** `peec_domains_report_daily`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d/connectors/peec-ai/manifest.json) at commit [`c3dfd9e36`](https://github.com/OWOX/owox-community-connectors/commit/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d), last changed 2026-12-14
- **Unique keys:** `date`, `domain`, `model_channel_id`
- **Time series:** yes, one row per key per `date`, loaded by date range

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. Report day. |
| `domain` | STRING | Domain | PK. Cited domain, such as example.com. |
| `model_channel_id` | STRING | Model Channel ID | PK. AI model channel: a stable ID of one AI surface, such as openai-0 or perplexity-1, that stays the same when the model behind it changes. |
| `classification` | STRING | Classification | CORPORATE, EDITORIAL, INSTITUTIONAL, OTHER, REFERENCE, UGC, COMPETITOR, OWN, RELATED, or the name of a custom domain classification. |
| `citation_count` | INTEGER | Citation Count | Citations of the domain: the numerator of its citation share. |
| `citation_rate` | FLOAT | Citation Rate | Average inline citations of the domain per chat that retrieved it. |
| `retrieval_count` | INTEGER | Retrieval Count | Distinct URL retrievals from the domain across all chats. |
| `retrieval_rate` | FLOAT | Retrieval Rate | Retrievals from the domain per chat in scope; can be above 1. |
| `retrieved_percentage` | FLOAT | Retrieved Percentage | Share of chats in scope that retrieved at least one URL from the domain, a ratio from 0 to 1. |
| `mentioned_brands` | STRING | Mentioned Brands | Brands mentioned alongside this source (JSON). Use it for gap analysis in SQL. Stored as a JSON string. |

# Example Questions

- Which domains do AI answers cite most often, by classification?
- Which domains are retrieved in the largest share of chats in each AI model channel?
