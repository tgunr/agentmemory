---
type: discovery
title: Duplicate "Three Dog Night" artist entries in Plex library
description: Two artist metadata items share the same name but different GUIDs
resource: agentmemory://observation/obs_my036ecc_5c4cb502a58d
tags: ["Plex duplicate artist", "metadata_items", "SQLite library database", "discovery"]
timestamp: 2026-12-23T12:05:46.908830+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 6
confidence: 1
---
# Summary

Queried the Plex library database and found two separate artist entries both titled "Three Dog Night" with distinct Plex GUIDs. One holds only 2 albums/25 tracks while the other aggregates 740 albums/6368 tracks including compilations, indicating a duplicate/mis-merged artist problem.

## Facts
- Artist id 1573: guid plex://artist/5d07bc02403c6402904aa1b1, 2 albums, 25 tracks
- Artist id 1601: guid plex://artist/5d07bbfc403c6402904a5ec9, 740 albums, 6368 tracks
- Albums under these artists include large compilations (e.g. "The Wonderful World Of The 60's - 100 Hit Songs" with 1039 tracks)
- Database: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db

## Concepts
- Plex duplicate artist
- metadata_items
- SQLite library database

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 6 · Confidence: 1_
