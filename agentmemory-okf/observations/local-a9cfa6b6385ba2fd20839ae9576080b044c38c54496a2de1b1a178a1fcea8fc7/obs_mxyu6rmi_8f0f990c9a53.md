---
type: CommandRun
title: Plex library scan and SQLite metadata query for Rockin Jukebox tracks
description: Terminal command extracted Plex token, triggered section refresh, and queried library database
resource: agentmemory://observation/obs_mxyu6rmi_8f0f990c9a53
tags: ["Plex Media Server", "SQLite database query", "library scan refresh", "metadata_items", "commandrun"]
timestamp: 2026-12-22T15:06:21.402850+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command retrieved the Plex authentication token from Preferences.xml, triggered a forced refresh of Plex library section 6 (HTTP 200), then queried the Plex library SQLite database to identify 118 tracks matching the file pattern '%Rockin Jukebox%'. All matched tracks are attributed to the artist 'Various Artists'. The command was auto-approved despite being flagged for sudo combined-flag privilege escalation.

## Facts
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml via sudo grep and cut
- curl triggered library section 6 refresh at http://127.0.0.1:32400/library/sections/6/refresh?force=1 returning HTTP 200
- SQLite database /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db queried for tracks matching file pattern '%Rockin Jukebox%'
- Query returned 118 tracks, all attributed to artist 'Various Artists' (id 47816)
- Sample tracks include titles like 'Storm in my heart', 'When I hold you', and 'Forever yours on Halloween night'
- Command executed in 22685ms with exit code 0; flagged for sudo privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database query
- library scan refresh
- metadata_items

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
