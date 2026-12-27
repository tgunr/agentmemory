---
type: CommandRun
title: SQLite read query on Plex Media Server library database
description: Inspected metadata_items for albums, tracks, artist, and album art entries
resource: agentmemory://observation/obs_mxyt17zr_e48ff8294891
tags: ["SQLite database query", "Plex Media Server library database", "metadata_items table", "music library organization", "commandrun"]
timestamp: 2026-12-22T14:34:03.063086+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only SQLite query was executed on the Plex Media Server library database to investigate music metadata. It revealed two "Unknown Album]" entries under the Various Artists artist, with track and album art details, suggesting potential duplicate or unidentified album entries in the library.

## Facts
- Query ran against com.plexapp.plugins.library.db via sudo sqlite3 -readonly, duration 3144ms, exit code 0
- Album IDs 2259867 and 2259876 both titled "Unknown Album]", metadata_type 9, parent_id 47816
- Artist ID 47816 is "Various Artists", metadata_type 8
- Track 2259877 "Storm in my heart" and track 2259878 "When I hold you" (metadata_type 10) belong to parent album 2259876
- Child counts: album 2259867 has 8 children, album 2259876 has 110 children
- Both albums have album_art rows (metadata_type 6) with local:// URLs and pv:ultraBlur JSON blur data
- Command was flagged for sudo with combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite database query
- Plex Media Server library database
- metadata_items table
- music library organization

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
