---
type: CommandRun
title: Plex DB metadata query for album GUID schemes and artists
description: Queried Plex Media Server SQLite database for album schemes under parent 1601 and artist rows
resource: agentmemory://observation/obs_my040ldl_b1ef2fbaae93
tags: ["Plex Media Server SQLite database", "metadata_items table", "GUID scheme analysis", "library_section_id=6", "commandrun"]
timestamp: 2026-12-23T12:29:15.705443+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Plex Media Server library database to analyze GUID scheme distribution for albums under parent ID 1601 and to locate specific artist metadata. The results show a mixed scheme environment with 116 local and 624 plex GUIDs for albums, and artist records appearing under both local:// and plex:// schemes, indicating hybrid metadata sources.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Albums under parent_id=1601 by GUID scheme: local=116, plex=624
- John Lennon artist rows: id=30433 (plex://artist/5d07bbfd403c6402904a65d4), id=30500 (local://30500)
- Other artist rows found: Cat Stevens (plex://artist/5d07bc9f403c64029052c4a5), Celine Dion (plex://artist/5d07bbfc403c6402904a5cdb), David Bowie (plex://artist/5d07bbfc403c6402904a5c32), Prince Far I, Prince Royce, Bozzio Levin Stevens, DJ Jazzy Jeff & the Fresh Prince, Steve Stevens
- Command used sudo with read-only sqlite3 access; exit code 0, no error

## Concepts
- Plex Media Server SQLite database
- metadata_items table
- GUID scheme analysis
- library_section_id=6

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
