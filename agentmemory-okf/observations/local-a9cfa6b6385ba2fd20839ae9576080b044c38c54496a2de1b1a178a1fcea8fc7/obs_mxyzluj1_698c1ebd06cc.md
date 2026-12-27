---
type: CommandRun
title: Plex database metadata query via sqlite3
description: Read-only sqlite3 query against Plex Media Server library database
resource: agentmemory://observation/obs_mxyzluj1_698c1ebd06cc
tags: ["sqlite3", "Plex Media Server", "metadata_items", "database query", "commandrun"]
timestamp: 2026-12-22T17:38:03.085953+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only sqlite3 query was executed against the Plex Media Server library database to inspect specific metadata_items rows and search for artists with titles starting with 'Tommy'. The command completed successfully with exit code 0, returning metadata for 'Various Artists', two 'Videos' entries, and three Tommy artist records, and was auto-approved despite being flagged for sudo privilege escalation.

## Facts
- Tool: terminal, command: sudo sqlite3 -readonly against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query selected id,title,parent_id,user_thumb_url,user_art_url,title_sort for metadata_items ids 2259988, 2259997, 47816
- Second query: id,title,user_thumb_url from metadata_items where metadata_type=8 and title LIKE 'Tommy%'
- Returned rows: id 47816 'Various Artists', id 2259988 'Videos' parent 47816, id 2259997 'Videos' parent 47816
- Tommy artist rows: id 14589 'Tommy James & The Shondells', id 39250 'Tommy Roe', id 258337 'Tommy Flanagan & Hank Jones'
- Exit code 0, no error, command auto-approved despite sudo privilege escalation flag
- Duration: 1241 ms

## Concepts
- sqlite3
- Plex Media Server
- metadata_items
- database query

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
