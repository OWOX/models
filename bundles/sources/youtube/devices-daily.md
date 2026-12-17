---
title: "Devices daily"
description: |
  Views and watch time per day, device type and operating system. The table that tells you whether the audience watches on a phone or at a desk.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — Devices daily node (`devices_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#device-type-and-operating-system"
    title: "YouTube API reference — Devices daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `devices_daily`
- **Default destination table:** `youtube_devices_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `device_type`, `operating_system`
- **Loads:** by date window (`incremental: range`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. Day in Pacific Time. Part of the key. |
| `device_type` | STRING | Device Type | PK. DESKTOP, MOBILE, TABLET, TV, GAME_CONSOLE, AUTOMOTIVE, WEARABLE or UNKNOWN_PLATFORM. Part of the key. |
| `operating_system` | STRING | Operating System | PK. ANDROID, IOS, WINDOWS, MACINTOSH, LINUX, CHROMECAST, SMART_TV, PLAYSTATION, XBOX, OTHER and others. Part of the key. |
| `views` | INTEGER | Views | Views on that device type and operating system that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time on that device type and operating system that day, minutes. |

# Example Questions

- Do viewers watch on a phone or at a desk, and does average watch time differ by device?

## Joins

- [Channel daily](./channel-daily.md) — `channel_id = channel_id`, `day = day` [N:1] — Sums to the day's views.
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
