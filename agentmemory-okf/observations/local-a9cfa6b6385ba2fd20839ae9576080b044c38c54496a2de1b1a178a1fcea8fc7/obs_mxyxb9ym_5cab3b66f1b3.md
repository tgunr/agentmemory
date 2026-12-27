---
type: CommandRun
title: Plex Maria album metadata retrieved via API
description: Terminal command extracted auth token and queried Plex library database
resource: agentmemory://observation/obs_mxyxb9ym_5cab3b66f1b3
tags: ["Plex Media Server API", "SQLite database query", "shell command execution", "Plex authentication token", "commandrun"]
timestamp: 2026-12-22T16:33:50.638851+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The terminal command extracted a Plex authentication token from Preferences.xml, queried the Plex library SQLite database to find the Maria album ID (2260187), and successfully fetched its XML metadata from the local Plex Media Server API. It also attempted to list activity titles. The operation required sudo privileges and was auto-approved by the system's smart approval mechanism.

## Facts
- Maria album ID is 2260187 with parent rating key 2260018
- Album is in Music library section ID 6
- Plex Media Server running locally on port 32400
- Auth token extracted from Preferences.xml via sudo grep
- Metadata database queried with sqlite3 readonly
- Command auto-approved by smart approval despite sudo privilege escalation flag
- curl requests to Plex API succeeded with exit code 0

## Concepts
- Plex Media Server API
- SQLite database query
- shell command execution
- Plex authentication token

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
