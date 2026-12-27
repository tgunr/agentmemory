---
type: CommandRun
title: Plex DB itunes query reveals active smbd mount usage
description: Remote SSH diagnostics on pve.local for Plex library and /alpha/media/itunes mount
resource: agentmemory://observation/obs_my21taq9_f6d4eb7a15f7
tags: ["Plex Media Server", "SQLite database query", "media_parts", "smbd", "lsof", "mount usage", "iTunes media library", "commandrun"]
timestamp: 2026-12-24T21:03:08.433171+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local queried the Plex Media Server SQLite library database for media_parts referencing "itunes" and checked active usage of the /alpha/media/itunes mount via lsof. The database contains 4 matching entries, all P!nk iTunes Festival London 2012 EP tracks under /alpha/media/music/, while lsof shows smbd (PID 2217883, user davec) actively accessing the itunes mount, indicating the mount remains in use even though Plex library references live under /alpha/media/music rather than directly on the itunes mount.

## Facts
- 4 media_parts in Plex library DB contain "itunes" in file path
- All 4 matches are P!nk iTunes Festival London 2012 EP tracks under /alpha/media/music/
- /alpha/media/itunes mount is actively used by smbd PID 2217883 (user davec)
- Plex DB path: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Section locations include /alpha/media/music as section 6
- Top media_parts root: /alpha/media/pictures/iPhoto L with 94516 entries
- SSH command executed on pve.local with 3763ms duration, exit code 0

## Concepts
- Plex Media Server
- SQLite database query
- media_parts
- smbd
- lsof
- mount usage
- iTunes media library

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/itunes`

_Importance: 5 · Confidence: 1_
