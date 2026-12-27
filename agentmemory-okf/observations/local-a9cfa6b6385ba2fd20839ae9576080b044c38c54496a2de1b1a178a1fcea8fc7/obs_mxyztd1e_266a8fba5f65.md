---
type: CommandRun
title: Archive Tommy T media and refresh Plex library
description: Moved Tommy T to staging archive, triggered Plex scan, verified 0 remaining DB rows
resource: agentmemory://observation/obs_mxyztd1e_266a8fba5f65
tags: ["Plex Media Server library refresh", "PlexOnlineToken authentication", "SQLite media_parts cleanup", "file archiving", "commandrun"]
timestamp: 2026-12-22T17:43:53.666688+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

Archived the Tommy T music directory into a dated staging path under /alpha/media/archive, confirmed 27 video files were moved, then triggered a Plex Media Server library refresh on section 6 using the PlexOnlineToken. After polling Plex activities, the library database showed zero remaining media_parts entries referencing /Tommy T/Videos, confirming the scan completed and stale references were cleared.

## Facts
- Moved /alpha/media/music/Tommy T to /alpha/media/archive/Tommy T (staging 2026-12-22)/Tommy T
- 27 video files found in the target Videos directory
- Plex library section 6 refresh returned HTTP 200 using PlexOnlineToken from Preferences.xml
- Plex activities polling completed with no active tasks remaining
- SQLite query on com.plexapp.plugins.library.db returned 0 media_parts rows for /Tommy T/Videos
- Command duration 21623ms, exit code 0, auto-approved despite sudo privilege escalation flag

## Concepts
- Plex Media Server library refresh
- PlexOnlineToken authentication
- SQLite media_parts cleanup
- file archiving

## Files
- `/alpha/media/archive/Tommy T (staging 2026-12-22)/Tommy T`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
