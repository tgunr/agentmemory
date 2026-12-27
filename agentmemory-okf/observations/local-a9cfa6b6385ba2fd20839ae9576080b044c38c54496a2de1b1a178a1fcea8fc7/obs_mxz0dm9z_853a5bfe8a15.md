---
type: CommandRun
title: Queried Plex Media Server metadata_items schema for count-related columns
description: Post-tool hook output from terminal command
resource: agentmemory://observation/obs_mxz0dm9z_853a5bfe8a15
tags: ["SQLite schema inspection", "Plex Media Server database", "metadata_items table", "commandrun"]
timestamp: 2026-12-22T17:59:38.759932+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite inspection of the Plex Media Server library database was performed to identify columns in metadata_items related to leaf, count, or children. The query returned media_item_count, rating_count, and tags_country as matching columns. The command triggered a sudo privilege escalation flag but was auto-approved and completed successfully.

## Facts
- Command: sudo sqlite3 -readonly on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- SQL query: PRAGMA table_info(metadata_items); filtered by grep -iE "leaf|count|children"
- Matching columns returned: media_item_count (INTEGER), rating_count (INTEGER), tags_country (varchar(255))
- Command was flagged for sudo combined-flag privilege escalation and auto-approved
- Exit code 0, no error, duration 1477 ms

## Concepts
- SQLite schema inspection
- Plex Media Server database
- metadata_items table

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
