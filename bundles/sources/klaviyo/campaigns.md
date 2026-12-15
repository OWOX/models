---
title: "Campaigns"
description: |
  Campaigns of the chosen channel (email, SMS or mobile push), one row per campaign, with its status, send strategy and send time.
  A snapshot: each run shows the campaigns as they are now.
tags: ["owox", "connector", "klaviyo"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json"
    title: "OWOX community connector Klaviyo — Campaigns node (`campaigns`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://developers.klaviyo.com/en/reference/api_overview"
    title: "Klaviyo API reference"
---

## Connector endpoint

- **Endpoint:** Klaviyo · `campaigns`
- **Default destination table:** `klaviyo_campaigns`
- **Connector version:** 1.0.1 — [`connectors/klaviyo/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88/connectors/klaviyo/manifest.json) at commit [`ec8e59fb0`](https://github.com/OWOX/owox-community-connectors/commit/ec8e59fb029bb6c1f4020bc45d502dfe7b3e1a88), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** no, one current row per key

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. Klaviyo campaign ID. |
| `name` | STRING | Name | Campaign name. |
| `status` | STRING | Status | Campaign status at load time, such as Draft, Scheduled, Sending, Sent or Cancelled. |
| `archived` | BOOLEAN | Archived | True when the campaign is archived. |
| `send_strategy` | STRING | Send Strategy | How the campaign sends: static, smart_send_time, throttled, immediate or ab_test_campaign. |
| `send_time` | DATETIME | Send Time | When the campaign was or will be sent, ISO 8601 with a UTC offset. Empty until a send job schedules it. |
| `scheduled_at` | DATETIME | Scheduled At | When the campaign was scheduled for a future send, ISO 8601 with a UTC offset. |
| `created_at` | DATETIME | Created At | When the campaign was created, ISO 8601 with a UTC offset. |
| `updated_at` | DATETIME | Updated At | When a user or the system last updated the campaign, ISO 8601 with a UTC offset. |

# Example Questions

- How many campaigns were sent each month, by send strategy?
- Which campaigns are scheduled but not sent yet?
