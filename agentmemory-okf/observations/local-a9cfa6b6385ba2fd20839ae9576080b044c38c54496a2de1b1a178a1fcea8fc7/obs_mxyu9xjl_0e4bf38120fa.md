---
type: CommandRun
title: Plex library SQLite query for Rockin Jukebox media
description: Ran sudo sqlite3 readonly query against Plex Media Server library database
resource: agentmemory://observation/obs_mxyu9xjl_0e4bf38120fa
tags: ["SQLite database query", "Plex Media Server library metadata", "sudo privilege escalation", "メディアライブラリ検査", "commandrun"]
timestamp: 2026-12-22T15:08:49.041678+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A readonly SQLite inspection of the Plex Media Server library database was performed to identify tracks whose file paths contain "Rockin Jukebox". The query returned 118 tracks all attributed to "Various Artists" with missing title/album metadata. The sudo command triggered a privilege escalation flag but was auto-approved and completed successfully.

## Facts
- Command: sleep 60; sudo sqlite3 -readonly "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db"
- Query searched media_parts.file LIKE '%Rockin Jukebox%' and joined metadata_items for tracks, albums, artists
- Result: 118 tracks found, all under artist "Various Artists" (ID 47816)
- Track sample showed empty title/album fields (|||Various Artists) for IDs 2259877-2259884
- Exit code 0, no error; duration 63230ms (dominated by sleep 60)
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval

## Concepts
- SQLite database query
- Plex Media Server library metadata
- sudo privilege escalation
- メディアライブラリ検査

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
