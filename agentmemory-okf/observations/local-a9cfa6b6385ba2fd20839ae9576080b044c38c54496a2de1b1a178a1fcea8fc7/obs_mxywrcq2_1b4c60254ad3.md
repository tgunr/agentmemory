---
type: CommandRun
title: Plex DELETE metadata item via API and SQLite verification
description: Deleted Plex library metadata item 2259877 using X-Plex-Token from Preferences.xml, then verified via SQLite
resource: agentmemory://observation/obs_mxywrcq2_1b4c60254ad3
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "SQLite database queries", "REST DELETE request", "metadata_items and media_parts tables", "commandrun"]
timestamp: 2026-12-22T16:18:21.098184+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the PlexOnlineToken from the Plex Media Server Preferences.xml, issued a DELETE request to the Plex API for metadata item 2259877 (which returned HTTP 400 Bad Request), and then queried the library SQLite database to confirm the item still exists (count=1) while finding 118 media_parts matching 'Rockin Jukebox'. This matters because the DELETE did not succeed via the API, yet the database still contains the referenced metadata.

## Facts
- Tool: terminal, duration 4725ms, status ok, no error
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- DELETE request sent to http://127.0.0.1:32400/library/metadata/2259877 with header X-Plex-Token
- API responded with HTTP 400 Bad Request HTML body
- SQLite query on com.plexapp.plugins.library.db returned count 1 for metadata_items id=2259877
- SQLite query returned count 118 for media_parts WHERE file LIKE '%Rockin Jukebox%'
- Command auto-approved by smart approval (flagged: sudo with combined-flag privilege escalation)

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- SQLite database queries
- REST DELETE request
- metadata_items and media_parts tables

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 5 · Confidence: 1_
