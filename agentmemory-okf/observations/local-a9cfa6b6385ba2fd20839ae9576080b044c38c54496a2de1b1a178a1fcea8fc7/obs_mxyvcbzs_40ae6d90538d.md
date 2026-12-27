---
type: CommandRun
title: Rockin Jukebox MP3 metadata and Plex DB inspection
description: Counted 118 tracks, inspected ID3 tags, queried Plex SQLite library database
resource: agentmemory://observation/obs_mxyvcbzs_40ae6d90538d
tags: ["ID3 tags", "MP3 metadata", "Plex Media Server", "SQLite database query", "commandrun"]
timestamp: 2026-12-22T15:38:40.696971+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to count MP3 files and inspect ID3 metadata for sample tracks in the Rockin Jukebox directory, then queried the Plex Media Server SQLite database to see how those tracks are indexed. The directory contains 118 files; sample tags confirm standard ID3 fields with embedded cover art. Plex DB shows all tracks attributed to "Various Artists" across 2 albums, while Plex activities indicated ongoing metadata updates.

## Facts
- Directory /alpha/media/music/Rockin Jukebox contains 118 MP3 files
- Sample ID3 tags show TIT2, TPE1, TALB, TPE2, TDRC fields with APIC cover art present (count 1)
- Plex database query shows all Rockin Jukebox tracks under artist "Various Artists" across 2 albums
- Plex activities endpoint showed metadata updating tasks for multiple artists
- Command used sudo to extract PlexOnlineToken from Preferences.xml and query com.plexapp.plugins.library.db via sqlite3

## Concepts
- ID3 tags
- MP3 metadata
- Plex Media Server
- SQLite database query

## Files
- `/alpha/media/music/Rockin Jukebox`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
