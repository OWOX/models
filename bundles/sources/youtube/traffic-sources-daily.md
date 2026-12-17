---
title: "Traffic sources daily"
description: |
  Views and watch time per day and traffic source type: YouTube search, suggested videos, browse (home and subscriptions), external links, playlists, channel pages, notifications, Shorts feed, advertising. Sums to the day's views; the table that says whether the audience came through YouTube or through you.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — Traffic sources daily node (`traffic_sources_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#traffic-source"
    title: "YouTube API reference — Traffic sources daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `traffic_sources_daily`
- **Default destination table:** `youtube_traffic_sources_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `traffic_source_type`
- **Loads:** by date window (`incremental: range`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. Day in Pacific Time. Part of the key. |
| `traffic_source_type` | STRING | Traffic Source Type | PK. YouTube's traffic source type: YT_SEARCH, RELATED_VIDEO, SUBSCRIBER (browse), EXT_URL (Google Search video results, embeds and links on other sites), PLAYLIST, YT_CHANNEL, NOTIFICATION, SHORTS, ADVERTISING, NO_LINK_OTHER (direct or unknown), END_SCREEN, YT_OTHER_PAGE, PLAYLIST_PAGE, HASHTAGS and others. Part of the key. |
| `views` | INTEGER | Views | Views from that source that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time from that source that day, minutes. |

# Example Questions

- Do people find the channel through YouTube search and suggestions, or do we bring them ourselves (external links, newsletters, ads)?
- Did the newsletter day show up as an EXT_URL spike?

## Joins

- [Channel daily](./channel-daily.md) — `channel_id = channel_id`, `day = day` [N:1] — Sums to the day's views exactly.
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
