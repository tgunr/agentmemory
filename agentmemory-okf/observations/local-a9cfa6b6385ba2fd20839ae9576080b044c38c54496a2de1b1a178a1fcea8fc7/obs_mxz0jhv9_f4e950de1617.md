---
type: CommandRun
title: Queried Plex library database for single-track albums
description: sqlite3 read-only query on Plex Media Server library DB
resource: agentmemory://observation/obs_mxz0jhv9_f4e950de1617
tags: ["SQLite database query", "Plex Media Server library metadata", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T18:04:12.981442+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Plex Media Server SQLite library database to retrieve 12 random albums containing exactly one track under library section 1601, outputting album names, track titles, and file paths. The read-only sqlite3 command ran via sudo and completed successfully with exit code 0 in approximately 3.3 seconds.

## Facts
- Executed sudo sqlite3 -readonly -separator ' | ' against com.plexapp.plugins.library.db
- SQL query selected metadata_type=9 albums under parent_id=1601 with exactly one metadata_type=10 child track
- Returned 12 random results including album title, track title, and media file path
- Command completed in 3295ms with exit code 0 and no errors
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- SQLite database query
- Plex Media Server library metadata
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
