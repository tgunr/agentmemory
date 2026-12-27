---
type: CommandRun
title: Read-only Plex library SQLite inspection
description: Queried metadata_items and taggings in com.plexapp.plugins.library.db
resource: agentmemory://observation/obs_mxytlvis_d307c48c20c4
tags: ["SQLite", "Plex Media Server", "metadata_items", "music library audit", "base de datos Plex", "commandrun"]
timestamp: 2026-12-22T14:50:06.676266+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite inspection of the Plex Media Server library database was performed to audit music tracks (metadata_type=10), verify no null titles, check tag references for a specific album, count media items matching 'Rockin Jukebox', and list existing playlists. The results confirm track entries exist with missing artwork, no null titles, 118 matching media items, and multiple playlists present.

## Facts
- Command used sudo sqlite3 -readonly against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- metadata_type=10 tracks with ids 2259877-2259879 returned rows with empty thumb/art URLs
- Guard query for null titles among metadata_type=10 returned count 0
- Taggings count for metadata_item_id=2259876 returned 0
- Media items matching file LIKE '%Rockin Jukebox%' returned count 118
- Playlists (metadata_type=15) listed include All Music, Fresh ❤️, ❤️ Tracks, Favorites, Recently Added, etc.
- Command duration 1781ms, exit code 0, auto-approved due to sudo privilege escalation flag

## Concepts
- SQLite
- Plex Media Server
- metadata_items
- music library audit
- base de datos Plex

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
