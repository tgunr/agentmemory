---
type: CommandRun
title: Plex media library query for Tommy T Videos
description: Terminal command extracted Plex token, queried library DB, and called Plex activities API
resource: agentmemory://observation/obs_mxyzun62_e229be36ca94
tags: ["Plex Media Server", "SQLite database query", "Plex API", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T17:44:53.450080+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A privileged terminal command was executed to investigate the Plex Media Server library. It extracted the Plex authentication token from Preferences.xml, queried the com.plexapp.plugins.library.db SQLite database for media items under "/Tommy T/Videos/", and called the Plex activities API. Results show artist "Tommy T" (id 2260375) with album "Videos" containing 26 tracks, with sample track metadata returned. The command was auto-approved despite being flagged for sudo privilege escalation.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried SQLite database /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Found artist "Tommy T" (id 2260375) with 26 tracks under path containing /Tommy T/Videos/
- Found album "Videos" (id 2260376) under artist Tommy T with 26 tracks
- Sample tracks returned with IDs 2260377-2260384, indices 1-8, titles including "When Angels Fall", "You're the Dream", "Lady Sunshine & Mr Moon"
- Total track count: 26; artist row thumb URL: metadata://posters/tv.plex.agents.music_34817e9add9e1599aea54e8ac516a8af3d7da2f3
- Plex activities API (http://127.0.0.1:32400/activities) returned no matching titles
- Command flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Command completed successfully: exit code 0, duration 3282ms

## Concepts
- Plex Media Server
- SQLite database query
- Plex API
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
