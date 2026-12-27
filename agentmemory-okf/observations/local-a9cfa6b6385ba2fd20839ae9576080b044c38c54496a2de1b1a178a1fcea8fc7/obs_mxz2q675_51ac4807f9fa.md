---
type: CommandRun
title: Plex album refresh returns 404, database queried
description: Terminal command to refresh Plex item 43140 after unmatch
resource: agentmemory://observation/obs_mxz2q675_51ac4807f9fa
tags: ["Plex Media Server API", "Plex library metadata", "SQLite database query", "Plex refresh endpoint", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T19:05:23.681418+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The terminal command attempted to refresh Plex album 43140 via the local Plex API but received a 404 response. It then queried the Plex library SQLite database directly, revealing that item 43140 is a parent album and item 43141 is a child track. The Plex token was extracted from Preferences.xml using sudo, and the command executed successfully despite being auto-approved after a privilege escalation flag.

## Facts
- Plex API refresh for metadata item 43140 returned HTTP 404
- Metadata item 43140 is "Classic Country Golden 50's Vol 1" with parent_id 1601 and agent tv.plex.agents.none
- Metadata item 43141 is "Honky-Tonk Man" with parent_id 43140 and agent local://
- Plex authentication token extracted from Preferences.xml via sudo grep
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- Plex Media Server API
- Plex library metadata
- SQLite database query
- Plex refresh endpoint
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
