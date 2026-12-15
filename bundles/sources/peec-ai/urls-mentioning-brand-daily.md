---
title: "URLs Mentioning Brand Daily"
description: |
  Source pages by day that mention your own brand: the third-party pages about you that AI answers use. One row is one such cited page on one day.
  Needs the OwnBrandId parameter.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — URLs Mentioning Brand Daily node (`urls_mentioning_brand_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `urls_mentioning_brand_daily`
- **Default destination table:** `peec_urls_mentioning_brand_daily`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/84cedebca021012c4963dfc198c5b374b6342998/connectors/peec-ai/manifest.json) at commit [`84cedebca`](https://github.com/OWOX/owox-community-connectors/commit/84cedebca021012c4963dfc198c5b374b6342998), last changed 2026-12-14
- **Unique keys:** `date`, `url`
- **Time series:** yes, one row per key per `date`, loaded by date range

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. Report day. FK to [URLs Report Daily](./urls-report-daily.md) |
| `url` | STRING | URL | PK. Address of the cited page. FK to [URLs Report Daily](./urls-report-daily.md) |
| `title` | STRING | Title | Page title; can be empty. |
| `classification` | STRING | Classification | HOMEPAGE, CATEGORY_PAGE, PRODUCT_PAGE, LISTICLE, COMPARISON, PROFILE, ALTERNATIVE, DISCUSSION, HOW_TO_GUIDE, ARTICLE, REVIEW, OTHER, or the name of a custom URL classification. |
| `citation_count` | INTEGER | Citation Count | Inline citations of the page in AI answers. |
| `citation_rate` | FLOAT | Citation Rate | Citations per retrieval: citation_count divided by retrieval_count. |
| `citation_position_sum` | FLOAT | Citation Position Sum | Sum of the page's citation ranks in each chat; divided by citation_position_count it gives the average rank, where 1 is the first source cited. |
| `citation_position_count` | INTEGER | Citation Position Count | Chats that cited the page inline. |
| `retrieval_count` | INTEGER | Retrieval Count | Distinct chats that retrieved the page. |

# Example Questions

- Which third-party pages that mention my brand do AI answers cite most?
- Which types of pages about my brand are retrieved most often?

## Joins

- [URLs Report Daily](./urls-report-daily.md) — `date = date`, `url = url` [1:1] — The same page on the same day in the report of all cited pages.
