---
type: CommandRun
title: Plex media library metadata inspection for Tommy T - Videos
description: Post-tool-call hook output from terminal command investigating Plex DB and media files
resource: agentmemory://observation/obs_mxyzjs5t_b28604dd7b64
tags: ["Plex Media Server database", "SQLite metadata inspection", "ffprobe media analysis", "music library metadata", "commandrun"]
timestamp: 2026-12-22T17:36:26.705365+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command listed music files under /alpha/media/music/Tommy T - Videos, probed an MP3's duration and encoder tag via ffprobe, then queried the Plex Media Server SQLite library database to map tracks to parent/artist metadata items. The first query succeeded, revealing tracks grouped under "Videos" attributed to "Various Artists", while a subsequent query errored because the column leafCount does not exist in metadata_items.

## Facts
- Command duration 2068ms, exit code 1 (is_error: true), task_id local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Directory listing of /alpha/media/music/Tommy T - Videos shows mp3 files owned by davec:davec, e.g. "01 - Tommy T - When Angels Fall.mp3" (8793884 bytes)
- ffprobe on "21 - Tommy T - Teenage Dream.mp3" reports duration=237.576000, TAG:encoder=Lavf61.7.103
- Plex SQLite DB query first SELECT returned 30 metadata rows; tracks have parent_id 2259988 ("Videos"), artist 47816 ("Various Artists"), titles include "- Teenage Dream", "T - When Angels Fall", etc.
- Second Plex query failed: "no such column: leafCount" in metadata_items table
- Plex database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db

## Concepts
- Plex Media Server database
- SQLite metadata inspection
- ffprobe media analysis
- music library metadata

## Files
- `/alpha/media/music/Tommy T - Videos`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
