---
type: CommandRun
title: Plex library SQLite query for Rockin' Jukebox metadata
description: Read-only sqlite3 against Plex Media Server library database
resource: agentmemory://observation/obs_mxyx3xya_f2c97dd8b93b
tags: ["Plex Media Server", "SQLite database query", "Plex metadata_items table", "sudo privilege escalation", "Plex Media Server", "commandrun"]
timestamp: 2026-12-22T16:28:08.482702+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to inspect music metadata for items matching "Rockin Jukebox". The query revealed 118 tracks, 118 albums, and a single artist "Rockin' Jukebox", indicating each track is organized as its own album. The command required sudo and was auto-approved despite a privilege escalation flag.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query matched media parts whose file path contains 'Rockin Jukebox'
- Results: 118 tracks, 118 albums, 1 artist named "Rockin' Jukebox" (id 2260018)
- Each track appears as its own album (1:1 track-to-album ratio)
- Sample tracks include "A beautiful sin", "A life of love", "A light in my heart", "A love so big", "A smile", "Almost have it all", "Alone", "Alone without you"
- Command used sudo sqlite3 -readonly; flagged for combined-flag privilege escalation and auto-approved
- Exit code 0, no error, duration 2679ms

## Concepts
- Plex Media Server
- SQLite database query
- Plex metadata_items table
- sudo privilege escalation
- Plex Media Server

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
