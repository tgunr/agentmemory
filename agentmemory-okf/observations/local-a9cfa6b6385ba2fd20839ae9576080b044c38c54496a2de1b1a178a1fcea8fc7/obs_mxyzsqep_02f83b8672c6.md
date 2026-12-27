---
type: CommandRun
title: SQLite query on Plex Media Server library database
description: Searched for media files matching 'Tommy T' using readonly sudo sqlite3
resource: agentmemory://observation/obs_mxyzsqep_02f83b8672c6
tags: ["Plex Media Server database", "SQLite readonly query", "media library metadata", "commandrun"]
timestamp: 2026-12-22T17:43:24.337998+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A readonly SQLite query was executed against the Plex Media Server library database to locate media files containing 'Tommy T' in their path. The query returned 27 results spanning Tommy T Videos, Tommy Tutone, and a Tommy Trash remix, confirming successful read access to the Plex library database.

## Facts
- Command: sudo sqlite3 -readonly on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query joined media_parts, media_items, and metadata_items tables to find files LIKE '%Tommy T%'
- Duration: 4009ms, exit_code: 0, status: ok, is_error: false
- Results included /alpha/media/music/Tommy T/Videos/ tracks 01-26 and /alpha/media/music/Tommy Tutone/ track
- One Dillon Francis & Kygo remix result also matched (Tommy Trash Remix)
- Command output was truncated; approval note mentions command was flagged (sudo with...

## Concepts
- Plex Media Server database
- SQLite readonly query
- media library metadata

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
