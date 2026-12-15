---
title: "Actions"
description: |
  One row per action (conversion) with attribution details: the partner credited with it, when the partner touch happened, how it was attributed,
  your order and customer IDs, the sale amount and the payout. An action is pending until its locking date and can be approved or reversed before then.
tags: ["owox", "connector", "impact-com"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/0d727e1dda200d7bc271b26b5a3b2620556110e2/connectors/impact-com/manifest.json"
    title: "OWOX community connector Impact.com — Actions node (`actions`)"
    last_modified: 2026-12-14
  - id: "vendor-reference"
    resource: "https://integrations.impact.com/brand-api-reference"
    title: "Impact Brand API reference"
---

## Connector endpoint

- **Endpoint:** Impact.com · `actions`
- **Default destination table:** `impact_actions`
- **Connector version:** 1.0.1 — [`connectors/impact-com/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/0d727e1dda200d7bc271b26b5a3b2620556110e2/connectors/impact-com/manifest.json) at commit [`0d727e1dd`](https://github.com/OWOX/owox-community-connectors/commit/0d727e1dda200d7bc271b26b5a3b2620556110e2), last changed 2026-12-14
- **Unique keys:** `id`
- **Time series:** yes, loaded by event date; each run reloads the last ReimportLookbackWindow days

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `id` | STRING | ID | PK. impact.com action ID. |
| `state` | STRING | State | PENDING (waiting for its locking date or approval; modified actions too), APPROVED (pays out the partner) or REVERSED (does not pay out). |
| `amount` | FLOAT | Amount | Sale amount of the action, in currency. |
| `payout` | FLOAT | Payout | Commission to be paid to the partner, in currency. |
| `currency` | STRING | Currency | Three-letter ISO 4217 code of the action's amount and payout. |
| `order_id` | STRING | Order ID | The order ID from your own site: the key to join your orders. |
| `event_date` | DATETIME | Event Date | When the order happened. |
| `promo_code` | STRING | Promo Code | Promo code used in the conversion; empty when none. |
| `customer_id` | STRING | Customer ID | Your own non-PII ID of the customer, as your site sends it. |
| `cleared_date` | DATETIME | Cleared Date | When the commission was cleared and paid out; empty until then. |
| `locking_date` | DATETIME | Locking Date | After this date the action can no longer change, and a pending action becomes approved. |
| `action_tracker` | STRING | Action Tracker | Name of the action tracker (event type) that recorded the action. |
| `referring_date` | DATETIME | Referring Date | When the attributed partner touch happened. |
| `referring_type` | STRING | Referring Type | How the action was attributed, such as CLICK_COOKIE. |
| `customer_status` | STRING | Customer Status | NEW or RETURNING, as your site sends it. |
| `media_partner_id` | STRING | Media Partner ID | ID of the partner credited with the action. |
| `referring_domain` | STRING | Referring Domain | Domain of the site where the winning click happened; can be empty. |
| `media_partner_name` | STRING | Media Partner Name | Name of the partner credited with the action. |

# Example Questions

- How many actions are pending, approved or reversed per media partner?
- What share of actions came from new customers, and with which promo codes?
- How long does it take from the partner touch to the order?
