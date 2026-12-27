---
type: CommandRun
title: Plex library database inspected via sqlite3
description: Post-tool-call observation of terminal command querying Plex Media Server SQLite database and activities API
resource: agentmemory://observation/obs_mxyy35fc_4fb9b3830eda
tags: ["Plex Media Server", "SQLite database query", "Plex API token", "sudo privilege escalation", "metadata_items", "media_parts", "commandrun"]
timestamp: 2026-12-22T16:55:31.128710+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect the Plex Media Server library database. It extracted the Plex auth token from Preferences.xml, ran several SQLite queries against com.plexapp.plugins.library.db confirming artist "Rockin' Jukebox" (ID 2260018) owns 118 tracks and 118 albums, and checked Various Artists (ID 47816) which has 3 child albums. A subsequent curl to the Plex activities API returned no results. The command required sudo and was auto-approved despite a privilege escalation flag.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried com.plexapp.plugins.library.db SQLite database with multiple SELECT statements about Rockin Jukebox files and artist 2260018
- Artist 2260018 "Rockin' Jukebox" has 118 tracks and 118 albums (metadata_type=9)
- Various Artists artist ID 47816 has 3 album children
- Artist 2260018 updated_at timestamp is 1797957169
- curl to http://127.0.0.1:32400/activities returned no title attributes
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Command duration 3594ms, exit_code 0, no error

## Concepts
- Plex Media Server
- SQLite database query
- Plex API token
- sudo privilege escalation
- metadata_items
- media_parts

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
