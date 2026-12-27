---
type: CommandRun
title: Plex Music Library Settings Inspection via SQLite and API
description: Terminal command querying Plex database and API for music library preferences
resource: agentmemory://observation/obs_mxyt2etz_515450780daf
tags: ["Plex Media Server", "SQLite database queries", "REST API", "Media library preferences", "Music library settings", "commandrun"]
timestamp: 2026-12-22T14:34:58.583318+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to inspect Plex Media Server music library preferences by querying the SQLite database and calling the Plex API for library section 6. The API returned XML settings showing metadata and analysis options such as sonic analysis enabled, local metadata preferred, track offsets disabled, and external lyrics enabled. This matters for understanding media library configuration and metadata handling behavior.

## Facts
- Tool: terminal, status ok, no error, duration 2717ms
- Command queried SQLite database at /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db for Music preferences
- Command also fetched settings via Plex API at http://127.0.0.1:32400/library/sections/6/prefs using PlexOnlineToken extracted from Preferences.xml
- API returned 13 settings including musicAnalysis=true, respectTags=true, useExternalLyrics=true, popularTracks=true, enableTrackOffsets=false
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- Plex Media Server
- SQLite database queries
- REST API
- Media library preferences
- Music library settings

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
