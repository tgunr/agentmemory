---
type: CommandRun
title: Plex Media Server SQLite query for Rockin Jukebox library audit
description: Extracted Plex token and queried library database to inspect artist metadata
resource: agentmemory://observation/obs_mxyxawgi_b70204407cdb
tags: ["Plex Media Server", "SQLite database query", "Plex token extraction", "library metadata audit", "commandrun"]
timestamp: 2026-12-22T16:33:33.138177+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command extracted the Plex authentication token from Preferences.xml and ran a read-only SQLite query against the Plex Media Server library database to audit metadata for artist "Rockin' Jukebox" (ID 2260018). Results showed 118 tracks and albums all from 2026, with no orphaned media parts, missing titles, or duplicate album titles, confirming consistent library data.

## Facts
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
- Command duration: 2037ms, exit code 0, no error
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried com.plexapp.plugins.library.db SQLite database read-only
- Artist "Rockin' Jukebox" has ID 2260018
- 118 tracks found for Rockin' Jukebox; 118 albums and 118 tracks under parent_id 2260018
- All 10 sample tracks dated 2026; no orphaned stale rows, no empty titles, no duplicate album titles
- Command was flagged for sudo privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database query
- Plex token extraction
- library metadata audit

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
