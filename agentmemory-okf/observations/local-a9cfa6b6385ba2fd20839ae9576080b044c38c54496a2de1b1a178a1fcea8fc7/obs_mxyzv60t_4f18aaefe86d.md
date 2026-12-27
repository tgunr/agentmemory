---
type: CommandRun
title: Plex metadata unmatch via API for item 2260375
description: Extracted PlexOnlineToken, called unmatch endpoint, verified SQLite row is cleared of custom artwork
resource: agentmemory://observation/obs_mxyzv60t_4f18aaefe86d
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "metadata unmatch", "SQLite metadata database", "commandrun"]
timestamp: 2026-12-22T17:45:17.885438+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command read the Plex authentication token from the server preferences file, used it to send an unmatch request to the local Plex Media Server API for metadata item 2260375, and received HTTP 200. It then queried the Plex library SQLite database to confirm item 2260375 "Tommy T" has no user thumb or art URLs. The operation succeeded and was auto-approved despite sudo privilege escalation flags.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- curl PUT to http://127.0.0.1:32400/library/metadata/2260375/unmatch with X-Plex-Token header returned HTTP 200
- SQLite query on com.plexapp.plugins.library.db returned row: 2260375|Tommy T|tv.plex.agents.none://2260375||| with empty user_thumb_url and user_art_url
- Command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval
- Terminal call duration 4351 ms, exit code 0, no error

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- metadata unmatch
- SQLite metadata database

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
