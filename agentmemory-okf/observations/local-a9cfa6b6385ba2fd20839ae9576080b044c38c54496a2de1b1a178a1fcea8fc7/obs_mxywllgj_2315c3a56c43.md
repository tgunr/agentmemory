---
type: CommandRun
title: Queried Plex Media Server SQLite library database
description: Explored music metadata hierarchy for tracks under 'Rockin Jukebox' folder
resource: agentmemory://observation/obs_mxywllgj_2315c3a56c43
tags: ["SQLite database query", "Plex Media Server library", "音楽メタデータ階層 / music metadata hierarchy", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T16:13:52.483682+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to inspect the music metadata structure for files under the Rockin Jukebox directory. The results revealed 118 tracks organized under 2 albums and 1 artist (Various Artists), demonstrating the parent-child relationship in Plex's metadata_items table. The command required sudo privilege escalation but was auto-approved.

## Facts
- Command used sudo sqlite3 -readonly on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query found MP3 files at /alpha/media/music/Rockin Jukebox/ with metadata_item_ids 2259868-2259872
- Track hierarchy: tracks join to parent albums join to grandparent artists
- Sample tracks (e.g., "A beautiful sin", "A life of love") belong to album "Almost have it all" (id 2259876) by artist "Various Artists" (id 47816)
- Counts: 118 total tracks, 2 distinct parent albums, 1 distinct grandparent artist
- Command was flagged for sudo combined-flag privilege escalation and auto-approved
- Duration: 3375ms, exit code 0, no error

## Concepts
- SQLite database query
- Plex Media Server library
- 音楽メタデータ階層 / music metadata hierarchy
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
