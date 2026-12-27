---
type: CommandRun
title: Plex SQLite query shows tracks misattributed to Three Dog Night
description: Readonly query on Plex library database
resource: agentmemory://observation/obs_mxz0lhis_9d5209592e82
tags: ["SQLite", "Plex Media Server library database", "metadata mismatch", "commandrun"]
timestamp: 2026-12-22T18:05:45.844983+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A readonly SQLite query was run on the Plex Media Server library database to find tracks attributed to artist "Three Dog Night". The results reveal a widespread metadata attribution issue where tracks by completely different artists are all listed under Three Dog Night. The audio files themselves live under /alpha/media/music/ in folders matching their actual artists.

## Facts
- Executed readonly sqlite3 query against /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Query filtered for artist ar.title='Three Dog Night', library_section_id=6, and tracks with exactly one child metadata item
- Output lists 20 tracks attributed to Three Dog Night but actually performed by Nancy Sinatra, Johnny O, Dave Matthews Band, Queen, Bob Marley, and others
- Music file paths are stored under /alpha/media/music/ organized by actual artist folders
- Command completed in 2311ms with status ok and no errors

## Concepts
- SQLite
- Plex Media Server library database
- metadata mismatch

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
