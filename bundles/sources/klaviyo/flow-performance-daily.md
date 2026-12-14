---
title: "Flow Performance Daily"
description: |
  Daily performance of flow messages from the Klaviyo Reporting API: recipients, deliveries, bounces, opens, clicks, unsubscribes, spam complaints,
  conversions and conversion value. One row is one message of one flow on one day and send channel; activity counts toward the day of the send.
tags: ["owox", "connector", "klaviyo"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/9b5f7487bfb61684f41b34e0aa9de642763d0e0c/connectors/klaviyo/manifest.json"
    title: "OWOX community connector Klaviyo — Flow Performance Daily node (`flow_performance_daily`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://developers.klaviyo.com/en/reference/api_overview"
    title: "Klaviyo API reference"
---

## Connector endpoint

- **Endpoint:** Klaviyo · `flow_performance_daily`
- **Default destination table:** `klaviyo_flow_performance_daily`
- **Connector version:** 1.0.1 — [`connectors/klaviyo/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/9b5f7487bfb61684f41b34e0aa9de642763d0e0c/connectors/klaviyo/manifest.json) at commit [`9b5f7487b`](https://github.com/OWOX/owox-community-connectors/commit/9b5f7487bfb61684f41b34e0aa9de642763d0e0c), last changed 2026-12-14
- **Unique keys:** `date`, `flow_id`, `flow_message_id`, `send_channel`
- **Time series:** yes, one row per key per `date`; each run reloads the last ReimportLookbackWindow days

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `date` | DATE | Date | PK. UTC day of the send, stamped from the request window (one request per day). |
| `flow_id` | STRING | Flow ID | PK. Flow ID; joins flows.id. FK to [Flows](./flows.md) |
| `flow_message_id` | STRING | Flow Message ID | PK. ID of the flow message. |
| `send_channel` | STRING | Send Channel | PK. Channel of the message: email, sms, push-notification or whatsapp. |
| `recipients` | INTEGER | Recipients | Messages sent: received and bounced emails and pushes, plus received and failed SMS. |
| `delivered` | INTEGER | Delivered | Messages received: emails, SMS and pushes. |
| `bounced` | INTEGER | Bounced | Email and push bounces. |
| `opens` | INTEGER | Opens | Email and push opens, repeat opens included. |
| `opens_unique` | INTEGER | Unique Opens | Unique email and push opens. |
| `open_rate` | FLOAT | Open Rate | Unique opens divided by received emails and pushes, a fraction from 0 to 1. |
| `clicks` | INTEGER | Clicks | Email and SMS clicks, repeat clicks included. |
| `clicks_unique` | INTEGER | Unique Clicks | Unique email and SMS clicks. |
| `click_rate` | FLOAT | Click Rate | Unique clicks divided by received emails and SMS, a fraction from 0 to 1. |
| `unsubscribes` | INTEGER | Unsubscribes | Unsubscribes. |
| `spam_complaints` | INTEGER | Spam Complaints | Spam complaints. |
| `conversions` | INTEGER | Conversions | Events of the conversion metric set in Conversion metric ID, such as Placed Order events. |
| `conversion_uniques` | INTEGER | Unique Conversions | Unique conversions of the conversion metric. |
| `conversion_value` | FLOAT | Conversion Value | Sum of the values of the conversion metric's events, such as the order totals of Placed Order events. |
| `revenue_per_recipient` | FLOAT | Revenue Per Recipient | conversion_value divided by the messages received (emails, SMS and pushes). |

# Example Questions

- Which flows brought the most conversion value this month?
- Which flow messages have the lowest unique open rate?
- How many messages did each flow deliver by day?

## Joins

- [Flows](./flows.md) — `flow_id = id` [N:1] — The flow the message belongs to.
