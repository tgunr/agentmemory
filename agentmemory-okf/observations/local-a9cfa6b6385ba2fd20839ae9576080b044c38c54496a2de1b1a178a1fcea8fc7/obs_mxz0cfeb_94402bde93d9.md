---
type: CommandRun
title: Count Plex seasons with exactly one episode via SQLite
description: Read-only query against Plex Media Server library database
resource: agentmemory://observation/obs_mxz0cfeb_94402bde93d9
tags: ["SQLite query", "Plex Media Server library database", "metadata_items table", "Plexメディアサーバー", "commandrun"]
timestamp: 2026-12-22T17:58:43.187573+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to count seasons in library section 6 that contain exactly one episode. The query returned 1347 such seasons. The command required sudo and was auto-approved despite a privilege escalation flag.

## Facts
- Query counted metadata_items where metadata_type=9 (seasons), library_section_id=6, with exactly 1 child metadata_item of type=10 (episodes)
- Result: 1347 seasons with exactly one episode
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Command used sudo with -readonly flag; exit code 0, duration 2862ms
- Command was flagged for combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite query
- Plex Media Server library database
- metadata_items table
- Plexメディアサーバー

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
