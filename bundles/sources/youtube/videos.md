---
title: "Videos"
description: |
  Every public upload with its metadata and lifetime counters as of the run: title, description, tags, category, duration, publish time, privacy, views, likes and comments. Built from the uploads playlist, one row per video, rewritten daily; the dimension table for Video daily.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json"
    title: "OWOX community connector YouTube Channel — Videos node (`videos`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/v3/docs/videos/list"
    title: "YouTube API reference — Videos"
---

## Connector endpoint

- **Endpoint:** YouTube Channel · `videos`
- **Default destination table:** `youtube_videos`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-data/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json)
- **Unique keys:** `video_id`
- **Loads:** in full on every run (snapshot)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `video_id` | STRING | Video ID | PK. The 11-character video ID (youtube.com/watch?v=…). Primary key; the join key to the analytics tables. |
| `channel_id` | STRING | Channel ID | FK to [Channel](./channel.md). The channel that owns the video. |
| `title` | STRING | Title | Video title as of the run. |
| `description` | STRING | Description | Full video description, including the links in it. |
| `published_at` | TIMESTAMP | Published At | When the video was published (UTC). |
| `tags` | JSON | Tags | Tags set in Studio, as a JSON array string. |
| `category_id` | STRING | Category ID | YouTube category id (28 = Science & Technology, 27 = Education, 22 = People & Blogs). |
| `default_language` | STRING | Default Language | Language of the title and description (BCP-47), when set. |
| `default_audio_language` | STRING | Default Audio Language | Language of the audio track, when set. |
| `live_broadcast_content` | STRING | Live Broadcast Content | none for uploads, live or upcoming for streams. |
| `thumbnail_url` | STRING | Thumbnail URL | URL of the 480×360 thumbnail. |
| `duration` | STRING | Duration | Length as an ISO 8601 duration (PT12M34S). Under PT1M is usually a Short. |
| `definition` | STRING | Definition | hd or sd. |
| `caption` | BOOLEAN | Caption | True when the video has captions. |
| `licensed_content` | BOOLEAN | Licensed Content | True when the video was uploaded to a channel linked to a YouTube content partner and claimed by that partner. |
| `privacy_status` | STRING | Privacy Status | public, unlisted or private. |
| `upload_status` | STRING | Upload Status | processed, uploaded, failed, rejected or deleted. |
| `license` | STRING | License | youtube (standard YouTube licence) or creativeCommon. |
| `embeddable` | BOOLEAN | Embeddable | Whether the video can be embedded on other sites. |
| `made_for_kids` | BOOLEAN | Made For Kids | True when the video is designated as made for kids. |
| `view_count` | INTEGER | View Count | Lifetime views as of the run. |
| `like_count` | INTEGER | Like Count | Lifetime likes as of the run (empty when hidden). |
| `comment_count` | INTEGER | Comment Count | Lifetime comments as of the run (empty when comments are off). |
| `favorite_count` | INTEGER | Favorite Count | Always 0: YouTube retired favourites in 2015 and still returns the field. Kept so the table matches the API. |
| `topic_categories` | JSON | Topic Categories | Wikipedia topic URLs YouTube assigned to the video, as a JSON array string. |

# Example Questions

- Which videos were published this quarter, how long are they, and which are Shorts (under a minute)?
- Which titles and tags do our best lifetime performers share?

## Joins

- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — Every video belongs to the channel.
