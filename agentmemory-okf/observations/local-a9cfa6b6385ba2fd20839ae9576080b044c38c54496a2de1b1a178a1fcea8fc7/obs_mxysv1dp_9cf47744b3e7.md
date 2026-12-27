---
type: CommandRun
title: Queried Plex Media Server library database for sections and locations
description: Read-only sqlite3 command via sudo against Plex library DB
resource: agentmemory://observation/obs_mxysv1dp_9cf47744b3e7
tags: ["SQLite database query", "Plex Media Server library sections", "media file locations", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T14:29:14.557704+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A read-only SQLite query was executed against the Plex Media Server library database to enumerate library sections and their file locations. The output revealed the full media library structure, mapping sections like TV Shows, Movies, Music, and Photos to corresponding directories under /alpha/media/. The command was automatically approved despite being flagged for sudo privilege escalation.

## Facts
- Database path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- 9 library sections returned: TV Shows (1), Movies (2), Other Videos (3), Home Videos (4), Audiobooks (5), Music (6), Photos (7), Radio (11)
- All section locations map to /alpha/media/* directories (tv, movies, videos, homevideo, audiobooks, music, pictures, radio)
- Command used sudo with -readonly flag; flagged for combined-flag privilege escalation and auto-approved
- Exit code 0, duration 1030 ms, no error

## Concepts
- SQLite database query
- Plex Media Server library sections
- media file locations
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
