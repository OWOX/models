---
title: "Playlist items"
description: |
  Which video sits in which playlist at which position: the bridge between playlists and videos. One row per placement, rewritten on every run.
tags: ["owox", "connector", "youtube"]
type: "OWOX Data Mart"
sources:
  - id: "owox-connector"
    resource: "https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json"
    title: "OWOX community connector YouTube Channel — Playlist items node (`playlist_items`)"
    last_modified: 2026-12-17
  - id: "vendor-reference"
    resource: "https://developers.google.com/youtube/v3/docs/playlistItems/list"
    title: "YouTube API reference — Playlist items"
---

## Connector endpoint

- **Endpoint:** YouTube Channel · `playlist_items`
- **Default destination table:** `youtube_playlist_items`
- **Connector version:** 1.1.0 — [`connectors/youtube-channel-data/manifest.json`](https://github.com/OWOX/owox-community-connectors/blob/main/connectors/youtube-channel-data/manifest.json)
- **Unique keys:** `playlist_item_id`
- **Loads:** in full on every run (snapshot)

# Schema

| Column | Type | Alias | Description |
|--------|------|-------|-------------|
| `playlist_item_id` | STRING | Playlist Item ID | PK. The placement of one video in one playlist. Primary key. |
| `playlist_id` | STRING | Playlist ID | FK to [Playlists](./playlists.md). The playlist. Joins youtube_playlists. |
| `video_id` | STRING | Video ID | FK to [Videos](./videos.md). The video. Joins youtube_videos and the analytics tables. |
| `position` | INTEGER | Position | Zero-based position of the video in the playlist. |
| `added_at` | TIMESTAMP | Added At | When the video was added to the playlist (UTC). |
| `video_published_at` | TIMESTAMP | Video Published At | When the video itself was published (UTC); empty when the video is private or deleted. |
| `title` | STRING | Title | Video title as of the run. |
| `video_owner_channel_id` | STRING | Video Owner Channel ID | The channel that uploaded the video; differs from the playlist's channel when a playlist holds other channels' videos. |
| `privacy_status` | STRING | Privacy Status | Privacy of the playlist item: public, unlisted or private. |

# Example Questions

- Which videos sit in the onboarding playlist, in what order, and which ones are in no playlist at all?

## Joins

- [Playlists](./playlists.md) — `playlist_id = playlist_id` [N:1] — The playlist the placement belongs to.
- [Videos](./videos.md) — `video_id = video_id` [N:1] — The video placed; a video can sit in several playlists, and another channel's video has no row in Videos.
