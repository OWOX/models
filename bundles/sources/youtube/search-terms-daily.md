---
title: "Search terms daily"
description: |
  The YouTube search terms that led viewers to the channel's videos, per day: views and watch time per term, the day's top 25 terms (YouTube's limit for this report). The demand side of YouTube search, comparable with Search Console queries. Sums to at most the YT_SEARCH row of Traffic sources daily.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — Search terms daily node (`search_terms_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#traffic-source"
    title: "YouTube API reference — Search terms daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `search_terms_daily`
- **Default destination table:** `youtube_search_terms_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `search_term`
- **Loads:** by date window (`incremental: day-by-day`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. The day, stamped from the request window (Pacific Time). Part of the key. |
| `search_term` | STRING | Search Term | PK. The term typed into YouTube search. Part of the key. |
| `views` | INTEGER | Views | Views that came from this term that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time that came from this term that day, minutes. |

# Example Questions

- Which YouTube search terms bring views, and do they match the queries the site ranks for in Search Console?
- Which terms grew this month against last?

## Joins

- [Channel daily](./channel-daily.md) — `channel_id = channel_id`, `day = day` [N:1] — The day's channel total; the YT_SEARCH row of Traffic sources daily is the ceiling these rows add up to (top 25 terms per day).
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
