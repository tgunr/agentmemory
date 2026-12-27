---
type: CommandRun
title: Plex SQLite query for Three Dog Night albums and tracks
description: Read-only sqlite3 query against Plex library database, section 6
resource: agentmemory://observation/obs_mxz0f2ly_e68ffac21e20
tags: ["Plex Media Server database", "SQLite query", "metadata_items table", "library_section_id", "commandrun"]
timestamp: 2026-12-22T18:00:46.582381+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only sqlite3 query was executed against the Plex Media Server library database to find albums by Three Dog Night in library section 6 that contain exactly one track. The query returned 6 albums with their track metadata and corresponding media file paths, confirming successful read access to the Plex database.

## Facts
- Database: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Library section ID: 6 (music), artist: Three Dog Night
- Query found 6 single-track albums by Three Dog Night with file paths under /alpha/media/music/
- Command ran with sudo and read-only flag, exit code 0, duration 2416ms
- No errors returned

## Concepts
- Plex Media Server database
- SQLite query
- metadata_items table
- library_section_id

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
