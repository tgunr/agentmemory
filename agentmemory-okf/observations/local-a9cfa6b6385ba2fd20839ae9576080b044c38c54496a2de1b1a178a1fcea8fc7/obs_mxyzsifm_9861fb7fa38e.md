---
type: CommandRun
title: Plex library database inspection for Tommy T media
description: Terminal command extracting Plex token and querying SQLite library DB
resource: agentmemory://observation/obs_mxyzsifm_9861fb7fa38e
tags: ["Plex Media Server", "SQLite database inspection", "Plex API token", "media library metadata", "sudo privilege escalation", "commandrun"]
timestamp: 2026-12-22T17:43:14.002475+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex authentication token from Preferences.xml and inspected the Plex Media Server SQLite library database to investigate media stored under paths containing "Tommy T". The queries revealed the content is organized under artist "Various Artists" with albums titled "Videos", and no legacy "Tommy T - Videos" rows exist. A subsequent Plex activities API call returned no results, and the command was auto-approved despite being flagged for sudo privilege escalation.

## Facts
- Command duration 2345ms, exit code 0, status ok, no error
- Extracted PlexOnlineToken from Preferences.xml using sudo grep and cut
- Queried com.plexapp.plugins.library.db SQLite database for media items with file paths containing '/Tommy T/'
- Query results: 26 items under artist "Various Artists"; albums "Videos" with 8 and 18 items; 0 rows matching 'Tommy T - Videos'; no sample tracks returned
- Plex activities API call (http://127.0.0.1:32400/activities) returned no titles
- Command was flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database inspection
- Plex API token
- media library metadata
- sudo privilege escalation

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `http://127.0.0.1:32400/activities`

_Importance: 5 · Confidence: 1_
