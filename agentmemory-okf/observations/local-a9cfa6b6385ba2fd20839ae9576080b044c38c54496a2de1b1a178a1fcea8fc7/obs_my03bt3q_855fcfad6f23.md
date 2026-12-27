---
type: CommandRun
title: Plex Media Server metadata_items schema inspection
description: Read-only SQLite query against Plex library database
resource: agentmemory://observation/obs_my03bt3q_855fcfad6f23
tags: ["SQLite database schema", "Plex Media Server", "metadata_items table", "commandrun"]
timestamp: 2026-12-23T12:09:59.318662+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

Ran a read-only SQLite command to dump the schema of the metadata_items table and attempt to select row id=2260255 from the Plex Media Server library database. The schema reveals the full column structure and indexing strategy used by Plex for media metadata storage.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Command used sudo sqlite3 -readonly to inspect schema and row id=2260255
- metadata_items table has columns including id, library_section_id, parent_id, metadata_type, guid, title, summary, duration, year, added_at, updated_at, hash, slug, is_adult, and many others
- Multiple indexes exist on metadata_items covering library_section_id, parent_id, title, guid, metadata_type, deleted_at, hash, added_at, originally_available_at, changed_at, and composite indexes
- Command completed successfully (status: ok, duration_ms: 1539, no error)

## Concepts
- SQLite database schema
- Plex Media Server
- metadata_items table

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
