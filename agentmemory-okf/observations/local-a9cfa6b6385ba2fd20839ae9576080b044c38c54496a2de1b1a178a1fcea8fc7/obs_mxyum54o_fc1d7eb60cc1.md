---
type: CommandRun
title: SQLite query on Plex library database fails due to missing column
description: post_tool_call hook output
resource: agentmemory://observation/obs_mxyum54o_fc1d7eb60cc1
tags: ["SQLite", "Plex Media Server database", "SQL query", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T15:18:18.744717+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A SQLite query against Plex Media Server's library database partially executed before failing on a non-existent column t.thumb_url. The artist aggregation query returned 'Various Artists|118' but the sample track query errored out. The sudo command was flagged for privilege escalation and auto-approved.

## Facts
- Ran sudo sqlite3 -readonly against Plex Media Server library database at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query searched for tracks containing 'Rockin Jukebox' in file path via metadata_items and media_parts joins
- First query succeeded: 'Various Artists|118' titles by artist
- Second query failed: 'no such column: t.thumb_url' at exit code 1
- Duration 2588ms, is_error true, status error
- Command flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite
- Plex Media Server database
- SQL query
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
