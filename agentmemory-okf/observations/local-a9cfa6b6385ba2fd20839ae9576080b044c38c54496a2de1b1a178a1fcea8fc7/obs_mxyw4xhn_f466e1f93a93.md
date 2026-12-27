---
type: CommandRun
title: Queried Plex database for Rockin Jukebox tracks
description: Read-only SQLite query against Plex Media Server library database
resource: agentmemory://observation/obs_mxyw4xhn_f466e1f93a93
tags: ["SQLite query", "Plex Media Server database", "metadata_items table joins", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T16:00:54.923940+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to find tracks whose file paths contain "Rockin Jukebox". The results show 118 tracks under "Various Artists" across 2 albums, with all sample tracks belonging to the album "Almost have it all". The command required sudo and was auto-approved despite being flagged for combined-flag privilege escalation.

## Facts
- Command: sudo sqlite3 -readonly against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query searched media_parts.file LIKE '%Rockin Jukebox%' across metadata_items joins
- Found 118 titles by "Various Artists", 2 distinct albums, 1 artist (id 47816)
- Sample tracks all from album "Almost have it all" with shared poster metadata://posters/6f8bdb1589dee01089749588c42524fef4dfb897
- Command flagged for sudo combined-flag privilege escalation, auto-approved by smart approval
- Duration: 4405ms, exit_code: 0, no error

## Concepts
- SQLite query
- Plex Media Server database
- metadata_items table joins
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
