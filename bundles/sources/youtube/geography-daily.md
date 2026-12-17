---
title: "Geography daily"
description: |
  Views, watch time, retention and engagement per country and day. One request per day; the table for where the audience is and whether it matches the markets you sell in.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — Geography daily node (`geography_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#user-geography"
    title: "YouTube API reference — Geography daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `geography_daily`
- **Default destination table:** `youtube_geography_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `country`
- **Loads:** by date window (`incremental: day-by-day`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. The day, stamped from the request window (Pacific Time). Part of the key. |
| `country` | STRING | Country | PK. Viewer country, ISO 3166-1 alpha-2, as YouTube reports it; ZZ when unknown. Part of the key. |
| `views` | INTEGER | Views | Views from that country that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time from that country that day, minutes. |
| `average_view_duration` | INTEGER | Average View Duration | Average seconds a view lasted. |
| `average_view_percentage` | FLOAT | Average View Percentage | Average share of the video watched, in percent. |
| `likes` | INTEGER | Likes | Net likes that day: likes added minus likes removed, so a day can be negative. |
| `dislikes` | INTEGER | Dislikes | Dislikes added that day (visible to the owner only). |
| `comments` | INTEGER | Comments | Comments posted that day. |
| `shares` | INTEGER | Shares | Shares through the Share button that day. |
| `subscribers_gained` | INTEGER | Subscribers Gained | Subscribers gained that day. |
| `subscribers_lost` | INTEGER | Subscribers Lost | Subscribers lost that day. |

# Example Questions

- Where is the audience, country by country, and does it match the markets we sell in?
- In which countries do viewers watch the largest share of a video?

## Joins

- [Channel daily](./channel-daily.md) — `channel_id = channel_id`, `day = day` [N:1] — Sums to the day's views; ZZ is the unknown country.
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
