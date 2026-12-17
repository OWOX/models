---
title: "Video traffic sources daily"
description: |
  Views and watch time per day, video and traffic source type: which video was found through YouTube search, which through Google Search, which through suggestions. Covers the channel's 200 most-viewed videos of all time: YouTube has no video × traffic source report, so the connector asks once per video. A video outside that list is counted in Traffic sources daily and Video daily, not here.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json"
    title: "OWOX community connector YouTube Channel Analytics — Video traffic sources daily node (`video_traffic_sources_daily`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/analytics/channel_reports#traffic-source"
    title: "YouTube API reference — Video traffic sources daily"
---

## Connector endpoint

- **Endpoint:** YouTube Channel Analytics · `video_traffic_sources_daily`
- **Default destination table:** `youtube_video_traffic_sources_daily`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-analytics/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-analytics/manifest.json)
- **Unique keys:** `channel_id`, `day`, `video_id`, `traffic_source_type`
- **Loads:** by date window (`incremental: range`, 3-day lag)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `channel_id` | STRING | Channel ID | PK. FK to [Channel](./channel.md). The channel, stamped from the Channel ID parameter. Part of the key. |
| `day` | DATE | Day | PK. Day in Pacific Time. Part of the key. |
| `video_id` | STRING | Video ID | PK. FK to [Videos](./videos.md). The video, stamped from the request. Part of the key; joins the YouTube Channel videos table. |
| `traffic_source_type` | STRING | Traffic Source Type | PK. Traffic source type: YT_SEARCH, EXT_URL, RELATED_VIDEO and the others in Traffic sources daily. Part of the key. |
| `views` | INTEGER | Views | Views of that video from that source that day. |
| `estimated_minutes_watched` | INTEGER | Estimated Minutes Watched | Watch time of that video from that source that day, minutes. |

# Example Questions

- Which videos are found through YouTube search, and which only through suggestions or our own links?
- Did the video we promoted in the newsletter get its views from EXT_URL, or from YouTube itself?

## Joins

- [Video daily](./video-daily.md) — `channel_id = channel_id`, `day = day`, `video_id = video_id` [N:1] — The video's day total these rows split by source.
- [Traffic sources daily](./traffic-sources-daily.md) — `channel_id = channel_id`, `day = day`, `traffic_source_type = traffic_source_type` [N:1] — The channel's total for that source and day; these rows cover the top 200 videos only.
- [Videos](./videos.md) — `video_id = video_id` [N:1] — Title, publish date and duration of the video.
- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel the day belongs to.
