---
type: CommandRun
title: Plex library query for Rockin Jukebox collection
description: Extracted Plex token and queried SQLite library DB for music metadata
resource: agentmemory://observation/obs_mxyyfw0b_3010144c54b0
tags: ["Plex Media Server", "SQLite database query", "API token extraction", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T17:05:25.451647+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex Media Server API token from Preferences.xml, waited 10 seconds, called the activities endpoint, then queried the Plex library SQLite database. The query revealed a "Rockin Jukebox" music collection with artist ID 2260255, album ID 2260256, and 118 total tracks. Six sample tracks were returned with their IDs, titles, and track indexes. The command required sudo privileges and was auto-approved despite being flagged for privilege escalation.

## Facts
- Command duration: 13203ms, exit code 0, status ok
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Called Plex activities API at http://127.0.0.1:32400/activities with X-Plex-Token header
- Queried com.plexapp.plugins.library.db SQLite database for Rockin Jukebox metadata
- Found artist "Rockin' Jukebox" (ID 2260255) with 118 tracks
- Found album "Rockin Jukebox" (ID 2260256) by artist "Rockin' Jukebox" with 118 tracks
- Sample tracks: IDs 2260257-2260262, indexes 1-6, titles include "Storm in my heart", "Only You Tonight", "When I hold you"
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database query
- API token extraction
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
