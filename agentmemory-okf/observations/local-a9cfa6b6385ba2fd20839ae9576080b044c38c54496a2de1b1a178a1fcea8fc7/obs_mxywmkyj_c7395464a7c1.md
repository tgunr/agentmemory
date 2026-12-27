---
type: CommandRun
title: Plex music matching investigation via journalctl and sqlite3
description: Diagnosing Plex Media Server incorrectly matching Rockin Jukebox tracks to "Storm in my heart" album candidate
resource: agentmemory://observation/obs_mxywmkyj_c7395464a7c1
tags: ["Plex Media Server", "music metadata matching", "journalctl", "sqlite3", "Plex library database", "音楽メタデータ照合", "commandrun"]
timestamp: 2026-12-22T16:14:38.491712+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic command was executed to investigate Plex Media Server music matching behavior. Journalctl logs revealed that many distinct tracks from the Rockin Jukebox artist directory are all being matched to the same candidate "Rockin' Jukebox - Storm in my heart", suggesting a metadata matching or fingerprinting issue. The command also queried the Plex library SQLite database for album "Storm in my heart" entries and Rockin% artists to cross-reference the problem.

## Facts
- Ran sudo journalctl -u plexmediaserver --since "09:53" filtered for Rockin Jukebox match lines
- Logs show multiple tracks under /alpha/media/music/Rockin Jukebox/ all reporting "Match: Candidate: Rockin' Jukebox - Storm in my heart (f8f7e485-3092-4b5c-9aad-b6399345516e)"
- Affected tracks include "When You Smile…", "Heaven", "When I hold you", "she never said goodbye", "Underneath the neon light", "If tomorrow takes you away", "Forever yours on Halloween night"
- Ran readonly sqlite3 against Plex library DB at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- SQL queried count of metadata_type=9 items titled "Storm in my heart" and top 5 metadata_type=8 artists LIKE 'Rockin%'
- Command completed successfully (is_error: false, duration_ms: 21205)
- Tool output was truncated after the album match lines section

## Concepts
- Plex Media Server
- music metadata matching
- journalctl
- sqlite3
- Plex library database
- 音楽メタデータ照合

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music/Rockin Jukebox/`

_Importance: 5 · Confidence: 1_
