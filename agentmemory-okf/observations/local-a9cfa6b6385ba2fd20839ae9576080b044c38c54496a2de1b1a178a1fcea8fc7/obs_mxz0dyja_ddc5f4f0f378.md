---
type: CommandRun
title: Queried Plex library DB for blank music track titles
description: Read-only sqlite3 query against Plex Media Server database
resource: agentmemory://observation/obs_mxz0dyja_ddc5f4f0f378
tags: ["SQLite query", "Plex Media Server database", "metadata_items table", "メディアライブラリ メタデータ", "commandrun"]
timestamp: 2026-12-22T17:59:54.646529+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to identify music tracks with blank titles. The query joined metadata_items to find parent items and tracks where title fields were empty, returning 15 examples. This appears to be a diagnostic step for cleaning up Plex library metadata.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query used metadata_items self-joins (metadata_type 9 for parent items, metadata_type 10 for tracks) to find blank titles
- Command ran with sudo, -readonly flag, tab separator, 60s timeout
- Duration: 1258 ms, exit code: 0, no error
- 15 blank title examples returned, e.g. id 1827 '' Soft Cell 'Tainted Love' 1828
- Command was flagged for sudo privilege escalation and auto-approved

## Concepts
- SQLite query
- Plex Media Server database
- metadata_items table
- メディアライブラリ メタデータ

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
