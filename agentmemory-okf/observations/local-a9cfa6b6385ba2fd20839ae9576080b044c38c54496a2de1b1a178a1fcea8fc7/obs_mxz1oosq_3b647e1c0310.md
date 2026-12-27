---
type: file_write
title: Write Plex database inspection script
description: Diagnostic bash script written to /tmp/inspect_tdn2.sh
resource: agentmemory://observation/obs_mxz1oosq_3b647e1c0310
tags: ["SQLite database inspection", "Plex Media Server library", "ffprobe audio metadata", "bash script", "file_write"]
timestamp: 2026-12-22T18:36:14.858443+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A diagnostic bash script was written to inspect the Plex Media Server library SQLite database and embedded audio metadata tags. It compares Plex-stored tags against ffprobe-read tags for album #1 Hits Of Country (id 22960) and investigates artist id 1601, including compilation album track counts and guid/tag matching.

## Facts
- Script /tmp/inspect_tdn2.sh written (1518 bytes), verified, dirs created
- Targets Plex SQLite DB at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Queries album id 22960 (#1 Hits Of Country) track files and Plex tag fields via sqlite3 readonly
- Uses ffprobe -show_format to read embedded audio TAG: title, artist, album, album_artist, track, genre for comparison
- Inspects album row 22960, artist rows 1601/1573, compilation album count (>1 track, not TDN) under artist 1601
- Compares tracks under artist 1601 by guid (local vs plex) and by tag

## Concepts
- SQLite database inspection
- Plex Media Server library
- ffprobe audio metadata
- bash script

## Files
- `/tmp/inspect_tdn2.sh`

_Importance: 3 · Confidence: 1_
