---
type: CommandRun
title: Plex library SQLite query for Three Dog Night artist
description: Read-only sqlite3 query against Plex Media Server metadata database
resource: agentmemory://observation/obs_mxz0ioca_4403a4422fe0
tags: ["SQLite", "Plex Media Server", "metadata_items table", "music library deduplication", "commandrun"]
timestamp: 2026-12-22T18:03:34.714271+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

An engineer ran a read-only sqlite3 query against the Plex Media Server library database to investigate duplicate Three Dog Night artist entries. The query confirmed artist id 1601 is a large entry with 741 albums and 6,369 tracks, while a second artist id 1573 shares the same name but a different guid, suggesting a deduplication or metadata merge issue in the music library.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Artist id 1601 (Three Dog Night) has guid plex://artist/5d07bbfc403c6402904a5ec9
- Duplicate artist id 1573 (Three Dog Night) exists with guid plex://artist/5d07bc02403c6402904aa1b1
- Artist 1601 has 741 albums (metadata_type=9) and 6369 tracks (metadata_type=10)
- First 10 albums of 1601 use local:// guids with mostly empty titles and release dates ranging from 1933 to 2002
- Track sample shows 9 tracks with null titles under parent albums local://10932 and local://11916
- Command exited with code 0, output captured in JSON, auto-approved despite sudo privilege escalation flag

## Concepts
- SQLite
- Plex Media Server
- metadata_items table
- music library deduplication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
