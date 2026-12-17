---
title: "Playlists"
description: |
  The channel's playlists (series, courses, product lines) with item counts and privacy. One row per playlist, rewritten on every run; the topic dimension for video performance.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json"
    title: "OWOX community connector YouTube Channel — Playlists node (`playlists`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/v3/docs/playlists/list"
    title: "YouTube API reference — Playlists"
---

## Connector endpoint

- **Endpoint:** YouTube Channel · `playlists`
- **Default destination table:** `youtube_playlists`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-data/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json)
- **Unique keys:** `playlist_id`
- **Loads:** in full on every run (snapshot)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `playlist_id` | STRING | Playlist ID | PK. The playlist ID (PL…). Primary key; joins youtube_playlist_items. |
| `channel_id` | STRING | Channel ID | FK to [Channel](./channel.md). The channel that owns the playlist. Joins youtube_channel. |
| `title` | STRING | Title | Playlist title as of the run. |
| `description` | STRING | Description | Playlist description. |
| `published_at` | TIMESTAMP | Published At | When the playlist was created (UTC). |
| `thumbnail_url` | STRING | Thumbnail URL | URL of the 480×360 playlist thumbnail. |
| `item_count` | INTEGER | Item Count | Number of videos in the playlist as of the run. |
| `privacy_status` | STRING | Privacy Status | public, unlisted or private. |

# Example Questions

- Which playlists (series, courses) does the channel run and how many videos does each hold?

## Joins

- [Channel](./channel.md) — `channel_id = channel_id` [N:1] — The channel that owns the playlist.
