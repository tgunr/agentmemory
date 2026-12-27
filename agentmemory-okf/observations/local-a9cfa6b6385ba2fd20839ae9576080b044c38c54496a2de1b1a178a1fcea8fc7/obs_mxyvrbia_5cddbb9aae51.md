---
type: CommandRun
title: Plex library database queried for Rockin Jukebox tracks
description: Terminal command extracted Plex token and ran SQLite queries against com.plexapp.plugins.library.db
resource: agentmemory://observation/obs_mxyvrbia_5cddbb9aae51
tags: ["Plex Media Server", "SQLite database query", "media metadata", "sudo privilege escalation", "PlexOnlineToken", "commandrun"]
timestamp: 2026-12-22T15:50:19.906677+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command retrieved the PlexOnlineToken from Preferences.xml then executed multiple SQLite SELECT queries on the Plex library database to find music tracks whose file paths contain "Rockin Jukebox". The queries returned 118 titles under Various Artists across 2 albums and 1 artist, with sample rows showing track IDs, titles, album names, and poster URLs. The command triggered a sudo privilege escalation flag but was auto-approved and completed successfully.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using grep and cut
- Ran readonly sqlite3 queries against com.plexapp.plugins.library.db searching media_parts.file LIKE '%Rockin Jukebox%'
- Results: 118 titles by Various Artists, 2 distinct albums, 1 artist (ID 47816, Various Artists)
- Sample tracks all belong to album "Almost have it all" by Various Artists with metadata://posters/ URLs
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Exit code 0, duration 3866ms, status ok, no error

## Concepts
- Plex Media Server
- SQLite database query
- media metadata
- sudo privilege escalation
- PlexOnlineToken

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
