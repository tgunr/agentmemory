---
type: CommandRun
title: Plex SQLite query reveals duplicate Three Dog Night artist entries
description: Terminal command inspecting Plex library database for metadata_items IDs 1573 and 1601
resource: agentmemory://observation/obs_my036lqk_fd439c83f3e0
tags: ["SQLite database", "Plex Media Server", "metadata_items", "taggings", "duplicate artist deduplication", "library database", "commandrun"]
timestamp: 2026-12-23T12:05:56.492998+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A readonly sqlite3 command was run against the Plex Media Server library database to investigate duplicate artist entries. The output shows two metadata_items (IDs 1573 and 1601) both titled "Three Dog Night" but with different Plex GUIDs, accompanied by extensive tagging data (genres, moods, styles, similar artists) for ID 1573. This indicates a deduplication or data cleanup context within the Plex library.

## Facts
- Command executed with duration 1293ms, status ok, no error
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Metadata item 1573: title "Three Dog Night", guid plex://artist/5d07bc02403c6402904aa1b1
- Metadata item 1601: title "Three Dog Night", guid plex://artist/5d07bbfc403c6402904a5ec9
- Both IDs are duplicate artist entries with different Plex GUIDs
- ID 1573 has tags including Pop/Rock (type 1), United States of America (type 8), MusicBrainz ID (type 314), multiple genres (type 301), moods (type 300), and similar artists (type 305)
- Third subquery retrieved child items (metadata_type=9) under parent_id 1601, limited to 5

## Concepts
- SQLite database
- Plex Media Server
- metadata_items
- taggings
- duplicate artist deduplication
- library database

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
