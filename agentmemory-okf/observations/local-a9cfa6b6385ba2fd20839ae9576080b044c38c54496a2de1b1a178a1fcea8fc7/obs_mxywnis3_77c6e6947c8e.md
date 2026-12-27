---
type: CommandRun
title: Plex log and database query for Rockin Jukebox match
description: Diagnosing repeated Plex Music library match for /alpha/media/music/Rockin Jukebox/Storm in my heart
resource: agentmemory://observation/obs_mxywnis3_77c6e6947c8e
tags: ["Plex Media Server", "music library matching", "journalctl", "SQLite database query", "commandrun"]
timestamp: 2026-12-22T16:15:22.323829+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Plex Media Server logs and its SQLite library database to investigate why "Rockin Jukebox - Storm in my heart" was being repeatedly matched. The logs show the directory under /alpha/media/music/Rockin Jukebox/Storm in my heart triggered a Music library update and the same candidate GUID f8f7e485-3092-4b5c-9aad-b6399345516e was matched many times in quick succession, suggesting a matching or scanning loop. The database query results were truncated and not captured.

## Facts
- Ran journalctl for plexmediaserver since 09:53, grepping for "Rockin Jukebox/Storm in my heart" variants
- Ran readonly sqlite3 query on Plex library DB com.plexapp.plugins.library.db for metadata_items with title LIKE %Jukebox% or %Rockin%
- Plex Media Server repeatedly logged "Match: Candidate: Rockin' Jukebox - Storm in my heart (f8f7e485-3092-4b5c-9aad-b6399345516e)" across many PIDs from Dec 22 09:53:19 to 09:53:32
- Library section 6 (Music) updated due to change in "/alpha/media/music/Rockin Jukebox/Storm in my heart"
- Tool output was truncated; sqlite3 results not visible

## Concepts
- Plex Media Server
- music library matching
- journalctl
- SQLite database query

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music/Rockin Jukebox/Storm in my heart`

_Importance: 5 · Confidence: 1_
