---
type: CommandRun
title: Plex library SQLite query for Rockin Jukebox tracks
description: Read-only sqlite3 query against Plex Media Server database
resource: agentmemory://observation/obs_mxysvh7l_be7a84a1cd6d
tags: ["SQLite database query", "Plex Media Server metadata_items", "sudo privilege escalation", "読み取り専用データベースアクセス", "commandrun"]
timestamp: 2026-12-22T14:29:35.073683+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was run against the Plex Media Server library database to identify tracks, albums, and artists associated with files containing "Rockin Jukebox". Results showed 20 tracks all attributed to "Various Artists" under album id 2259876, with NULL title_sort values. The command triggered a sudo privilege escalation flag but was auto-approved and completed successfully.

## Facts
- Command: sudo sqlite3 -readonly on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query searched media_parts.file LIKE '%Rockin Jukebox%' and returned TRACKS, ALBUMS, ARTISTS sections
- 20 tracks returned (ids 2259877-2259896), all with NULL title_sort, album id 2259876, artist id 47816 "Various Artists"
- 2 albums: 2259867 and 2259876, both "Various Artists"; 1 artist: 47816 "Various Artists"
- Exit code 0, duration 3027ms, no error; command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- SQLite database query
- Plex Media Server metadata_items
- sudo privilege escalation
- 読み取り専用データベースアクセス

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
