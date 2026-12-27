---
type: CommandRun
title: SQLite query finds 1347 single-track albums in Plex library
description: Ran sudo sqlite3 against Plex Media Server library database
resource: agentmemory://observation/obs_mxz0cmiw_3b1ba1df615b
tags: ["SQLite database query", "Plex Media Server metadata_items", "single-track albums", "TSV export", "commandrun"]
timestamp: 2026-12-22T17:58:52.424058+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to identify all single-track albums in library section 6. The query joins metadata_items to find albums with exactly one track, ordered by artist and album title case-insensitively. 1347 such albums were found and exported to a TSV file at /tmp/single_track_albums.tsv, with the first 20 rows displayed as preview.

## Facts
- Command queried /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- SQL query selects albums (metadata_type=9) in library_section_id=6 that have exactly one track child (metadata_type=10)
- Results written to /tmp/single_track_albums.tsv with tab separator
- wc -l reports 1347 single-track albums found
- head -20 shows sample rows including MTV Unplugged (10,000 Maniacs), 808 Archives (Pt. IV) (808 State), Stay On These Roads (a-ha)
- Exit code 0, duration 1889ms, no error
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite database query
- Plex Media Server metadata_items
- single-track albums
- TSV export

## Files
- `/tmp/single_track_albums.tsv`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
