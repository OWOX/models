---
title: "External sites daily"
description: |
  Where the external views came from, per day: YouTube's EXT_URL traffic split by the site or app that sent it, the day's top 25. 'Google Search' is video results on Google, a domain is a link or an embed on that site, an app id is an app. Counts views from links, not plays of embedded videos. Sums to at most the EXT_URL row of Traffic sources daily.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — External sites daily node (`embed_sites_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#traffic-source"
    title: "YouTube API reference — External sites daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `embed_sites_daily`
- **Default destination table:** `youtube_embed_sites_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `embed_site`
- **Loads:** by date window (`incremental: day-by-day`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. The day, stamped from the request window (Pacific Time). Part of the key. |
| `embed_site` | STRING | Embed Site | PK. The external site or app, as YouTube reports it in insightTrafficSourceDetail for EXT_URL: 'Google Search' (video results on Google), a domain such as example.com (embeds and links), or an app id. Part of the key. |
| `views` | INTEGER | Views | Views from that site or app that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time from that site that day, minutes. |

# Example Questions

- How many views a day does Google Search send to the channel, and is it growing?
- Which sites link to or embed our videos, and do views from our own site count as reach or as on-site engagement?

## Joins

- [Channel daily](./channel-daily.md) — `channel_id = channel_id`, `day = day` [N:1] — The day's channel total; the EXT_URL row of Traffic sources daily is the ceiling these rows add up to (top 25 sites per day).
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
