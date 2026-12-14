---
title: "Campaign Insights"
description: |
  Daily spend, impressions, clicks and conversions per ChatGPT Ads campaign. One row is one campaign on one day.
  Spend is in the ad account's currency; the campaign name and status are as they were at load time.
tags: ["owox", "connector", "chatgpt-ads"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/6ca7ece57e96eb8a941ec7c7ca194f38769a3740/connectors/chatgpt-ads/manifest.json"
    title: "OWOX community connector ChatGPT Ads — Campaign Insights node (`campaign_insights`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://developers.openai.com/ads/api-overview"
    title: "OpenAI Advertiser API reference"
---

## Connector endpoint

- **Endpoint:** ChatGPT Ads · `campaign_insights`
- **Default destination table:** `chatgpt_ads_campaign_insights`
- **Connector version:** 1.0.1 — [`connectors/chatgpt-ads/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/6ca7ece57e96eb8a941ec7c7ca194f38769a3740/connectors/chatgpt-ads/manifest.json) at commit [`6ca7ece57`](https://github.com/OWOX/owox-community-connectors/commit/6ca7ece57e96eb8a941ec7c7ca194f38769a3740), last changed 2026-12-14
- **Unique keys:** `date`, `campaign_id`
- **Time series:** yes, one row per key per `date`, loaded by date range

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. Day in the ad account's time zone. |
| `campaign_id` | STRING | Campaign ID | PK. ChatGPT Ads campaign ID. |
| `campaign_name` | STRING | Campaign Name | Campaign name. |
| `campaign_status` | STRING | Campaign Status | Current campaign status at load time (not historical). |
| `spend` | FLOAT | Spend | Spend in the ad account's currency. |
| `impressions` | INTEGER | Impressions | Ad impressions recorded that day. |
| `clicks` | INTEGER | Clicks | Ad clicks recorded that day. Clicks on product cards are a separate metric and are not counted here. |
| `conversions` | INTEGER | Conversions | Goal conversions, click-through and view-through, counted with the ad account's default attribution policy. |

# Example Questions

- How much did each campaign spend per day, and how many conversions did it bring?
- Which campaigns have the highest clicks per impression this month?
- What did one conversion cost per campaign last week?
