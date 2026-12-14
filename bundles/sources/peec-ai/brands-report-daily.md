---
title: "Brands Report Daily"
description: |
  Brand metrics by day and AI model channel: visibility, share of voice, sentiment, position and win rate, with the raw counts to re-aggregate.
  One row is one brand on one day in one AI model channel, such as openai-0 or perplexity-1.
tags: ["owox", "connector", "peec-ai"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d/connectors/peec-ai/manifest.json"
    title: "OWOX community connector Peec AI — Brands Report Daily node (`brands_report_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://docs.peec.ai/api/introduction"
    title: "Peec AI Customer API reference"
---

## Connector endpoint

- **Endpoint:** Peec AI · `brands_report_daily`
- **Default destination table:** `peec_brands_report_daily`
- **Connector version:** 1.0.1 — [`connectors/peec-ai/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d/connectors/peec-ai/manifest.json) at commit [`c3dfd9e36`](https://github.com/OWOX/owox-community-connectors/commit/c3dfd9e361020a0bf4921cf5ff82cc3d7ca8764d), last changed 2026-12-14
- **Unique keys:** `date`, `brand_id`, `model_channel_id`
- **Time series:** yes, one row per key per `date`, loaded by date range

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. Report day. |
| `brand_id` | STRING | Brand ID | PK. Brand ID; joins brands.id. FK to [Brands](./brands.md) |
| `model_channel_id` | STRING | Model Channel ID | PK. AI model channel: a stable ID of one AI surface, such as openai-0 or perplexity-1, that stays the same when the model behind it changes. |
| `brand_name` | STRING | Brand Name | Brand name. |
| `visibility` | FLOAT | Visibility | Ratio from 0 to 1. |
| `visibility_count` | INTEGER | Visibility Count | Chats that mention the brand; visibility is visibility_count divided by visibility_total. |
| `visibility_total` | INTEGER | Visibility Total | All chats in the row: the denominator of visibility and win_rate. |
| `share_of_voice` | FLOAT | Share Of Voice | Ratio from 0 to 1. |
| `sentiment` | FLOAT | Sentiment | Score from 0 to 100. |
| `sentiment_sum` | FLOAT | Sentiment Sum | Sum of the sentiment scores; sentiment is (sentiment_sum / sentiment_count / 2 + 0.5) × 100. |
| `sentiment_count` | INTEGER | Sentiment Count | Chats that got a sentiment score; chats with a neutral tone toward the brand get none. |
| `position` | FLOAT | Position | Average rank; 1 is the best. |
| `position_sum` | FLOAT | Position Sum | Sum of the brand's ranks; position is position_sum divided by position_count. |
| `position_count` | INTEGER | Position Count | Chats in which the brand has a rank: the denominator of position. |
| `win_rate` | FLOAT | Win Rate | Share of chats in which the brand is mentioned and ranks first, a ratio from 0 to 1: win_count divided by visibility_total. |
| `win_count` | INTEGER | Win Count | Chats in which the brand is mentioned and ranks first. |
| `mention_count` | INTEGER | Mention Count | Mentions of the brand; share_of_voice is this count divided by the mentions of all brands in the same day and channel. |

# Example Questions

- How did the visibility of each brand change week by week, from the visibility counts and totals?
- In which AI model channels does my brand have the best average position?
- Which brand wins the most chats by ranking first?

## Joins

- [Brands](./brands.md) — `brand_id = id` [N:1] — The tracked brand the row measures.
