---
type: CommandRun
title: SQLite query on Plex library database failed: missing leafCount column
description: sudo sqlite3 readonly query against com.plexapp.plugins.library.db
resource: agentmemory://observation/obs_mxz0daqj_bd4114a8f63e
tags: ["SQLite", "Plex Media Server database", "metadata_items schema", "SQL query debugging", "commandrun"]
timestamp: 2026-12-22T17:59:23.803801+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A readonly sqlite3 query against the Plex Media Server library database failed because the column leafCount does not exist on metadata_items. The command was run with sudo and auto-approved despite the privilege escalation flag. The intent was to count single-track albums and inspect leafCount inconsistencies in library section 6.

## Facts
- Command: sudo sqlite3 -readonly -separator tab on Plex Media Server library database
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Error: no such column: a.leafCount in metadata_items table
- Exit code: 1, duration: 1602ms, status: error
- Query targeted music albums (metadata_type=9) in library section 6 to audit single-track albums and leafCount values
- Command was flagged for sudo privilege escalation and auto-approved by smart approval

## Concepts
- SQLite
- Plex Media Server database
- metadata_items schema
- SQL query debugging

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
