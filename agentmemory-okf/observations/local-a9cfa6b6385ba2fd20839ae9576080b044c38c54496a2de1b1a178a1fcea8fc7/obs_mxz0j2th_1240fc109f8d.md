---
type: CommandRun
title: Plex library SQLite query analyzes single-track albums
description: Readonly sqlite3 against Plex Media Server library DB
resource: agentmemory://observation/obs_mxz0j2th_1240fc109f8d
tags: ["SQLite", "Plex Media Server", "metadata_items library database", "database query", "commandrun"]
timestamp: 2026-12-22T18:03:53.477832+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

Ran a readonly SQLite diagnostic against the Plex Media Server library database to inspect single-track albums and artist distribution. Results show 1601 single-track albums, with Three Dog Night dominating at 316, and an even split between plex:// and local:// track GUIDs. The command was flagged for sudo privilege escalation but auto-approved.

## Facts
- Executed readonly sqlite3 query on /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db via sudo, auto-approved despite privilege escalation flag
- 1601 albums have exactly one track; sample includes Kill Bill Vol. 1 OST, Freestyle Greatest Beats Vol. 9, A Very Special Christmas 3, Acid Jazz Test Part 2
- Track GUID breakdown: 3215 plex:// vs 3154 local:// among single-track albums
- Artists with >10 single-track albums: Three Dog Night (316), Johnny Horton (13), Bob Dylan (13), Los Panchos (11)
- Command completed in 1203 ms with exit code 0 and no error

## Concepts
- SQLite
- Plex Media Server
- metadata_items library database
- database query

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
