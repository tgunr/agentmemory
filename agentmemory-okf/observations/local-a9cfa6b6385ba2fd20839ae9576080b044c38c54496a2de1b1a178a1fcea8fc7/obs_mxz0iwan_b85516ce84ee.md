---
type: CommandRun
title: SQLite query on Plex Media Server library database
description: Investigated duplicate Three Dog Night artist entries and album counts
resource: agentmemory://observation/obs_mxz0iwan_b85516ce84ee
tags: ["Plex Media Server library database", "SQLite metadata_items query", "音楽ライブラリ重複アーティスト調査", "music library deduplication", "commandrun"]
timestamp: 2026-12-22T18:03:45.023963+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A readonly SQLite query was executed against the Plex Media Server library database to investigate music library metadata. It revealed a duplicate "Three Dog Night" artist (IDs 1573 and 1601) with differing album counts and GUID schemes, plus statistics on blank-titled albums and single-track albums per artist, likely as part of library cleanup or deduplication analysis.

## Facts
- Query ran against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db using readonly sqlite3
- Two artist entries named "Three Dog Night": id 1573 (plex://artist/5d07bc02403c6402904aa1b1, 2 albums) and id 1601 (plex://artist/5d07bbfc403c6402904a5ec9, 741 albums)
- Artist 1601 has 741 albums: 19 with blank title, 722 non-blank, 116 local:// GUIDs, 625 plex:// GUIDs
- Artist 1573 has 2 albums, both with plex:// GUIDs
- Single-track album top 5: Three Dog Night (316), Johnny Horton (13), Bob Dylan (13), Los Panchos (11), Frank Zappa (10)
- Command was flagged for sudo privilege escalation and auto-approved; exit code 0, no error

## Concepts
- Plex Media Server library database
- SQLite metadata_items query
- 音楽ライブラリ重複アーティスト調査
- music library deduplication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
