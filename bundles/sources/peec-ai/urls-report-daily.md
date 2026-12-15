---
title: "URLs Report Daily"
description: |
  Source pages by day: which URLs AI answers retrieved and cited, with their page type and the brands mentioned alongside.
  One row is one cited page on one day.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — URLs Report Daily node (`urls_report_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `urls_report_daily`
- **Default destination table:** `peec_urls_report_daily`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json) at commit [`84cedebca`](https://github.com/OWOX/owox-community-connectors/commit/84cedebca021012c4963dfc198c5b374b6342998), last changed 2026-12-14
- **Unique keys:** `date`, `url`
- **Time series:** yes, one row per key per `date`, loaded by date range

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. Report day. |
| `url` | STRING | URL | PK. Address of the cited page. |
| `title` | STRING | Title | Page title; can be empty. |
| `classification` | STRING | Classification | HOMEPAGE, CATEGORY_PAGE, PRODUCT_PAGE, LISTICLE, COMPARISON, PROFILE, ALTERNATIVE, DISCUSSION, HOW_TO_GUIDE, ARTICLE, REVIEW, OTHER, or the name of a custom URL classification. |
| `citation_count` | INTEGER | Citation Count | Inline citations of the page in AI answers. |
| `citation_rate` | FLOAT | Citation Rate | Citations per retrieval: citation_count divided by retrieval_count. |
| `citation_position_sum` | FLOAT | Citation Position Sum | Sum of the page's citation ranks in each chat; divided by citation_position_count it gives the average rank, where 1 is the first source cited. |
| `citation_position_count` | INTEGER | Citation Position Count | Chats that cited the page inline. |
| `retrieval_count` | INTEGER | Retrieval Count | Distinct chats that retrieved the page. |
| `mentioned_brands` | STRING | Mentioned Brands | Brands mentioned alongside this source (JSON). Use it for gap analysis in SQL. Stored as a JSON string. |

# Example Questions

- Which pages do AI answers cite most, and what type of page is each?
- Which listicles and comparison pages are cited most often?
