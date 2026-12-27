---
type: CommandRun
title: Plex Media Server SQLite library database query
description: Read-only inspection of music metadata via sudo sqlite3 against Plex library DB
resource: agentmemory://observation/obs_mxz0faoa_18f566973db8
tags: ["SQLite", "Plex Media Server", "metadata_items table", "music library analysis", "Banco de datos SQLite", "commandrun"]
timestamp: 2026-12-22T18:00:57.034962+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to analyze music metadata. It examined artist Three Dog Night (1601), album Kill Bill Vol. 1 Original Soundtrack (2595) which has only one track, and aggregated single-track albums across the library, finding 653 such artists with Three Dog Night dominating at 316 single-track albums.

## Facts
- Database: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Command used sudo -readonly with sqlite3, duration 1371ms, exit code 0
- Artist ID 1601 is Three Dog Night (guid plex://artist/5d07bbfc403c6402904a5ec9), with 741 albums (metadata_type=9)
- Album ID 2595 is Kill Bill Vol. 1 Original Soundtrack (PA Version), parent_id 1601, added_at 1566351112
- Album 2595 contains exactly 1 track: ID 2596 Bang Bang (My Baby Shot Me Down)
- 653 artists have single-track albums in library_section_id=6
- Top single-track album artist: Three Dog Night with 316, followed by Johnny Horton (13), Bob Dylan (13)
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- SQLite
- Plex Media Server
- metadata_items table
- music library analysis
- Banco de datos SQLite

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
