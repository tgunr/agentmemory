---
type: CommandRun
title: Plex artist metadata investigation via SQLite and API
description: Diagnostic query of Plex library database and thumb/art endpoints for artist 2260018
resource: agentmemory://observation/obs_mxyx7dl1_7cf2a1b02c0c
tags: ["Plex Media Server", "SQLite database query", "Plex API", "metadata_items table", "commandrun"]
timestamp: 2026-12-22T16:30:48.709195+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command inspected Plex Media Server's library database and API to investigate missing artwork for artist "Rockin' Jukebox" (ID 2260018). The SQLite query confirmed the artist has 118 albums and 118 tracks but no thumb or art URLs set, and subsequent curl requests to the Plex API thumb and art endpoints both returned 404, confirming the artwork is unavailable through the server API.

## Facts
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using grep and cut
- Queried com.plexapp.plugins.library.db SQLite database for artist id=2260018 titled "Rockin' Jukebox" with empty user_thumb_url and user_art_url
- Found 118 albums (metadata_type=9) and 118 tracks (metadata_type=10) under artist 2260018
- Sample albums returned metadata://posters/... URLs rather than direct image URLs
- Plex API thumb endpoint /library/metadata/2260018/thumb returned HTTP 404 text/html 85 bytes
- Plex API art endpoint /library/metadata/2260018/art returned HTTP 404 text/html 85 bytes
- Command used sudo for privilege escalation and was auto-approved by smart approval
- Command duration was 1268ms with exit code 0

## Concepts
- Plex Media Server
- SQLite database query
- Plex API
- metadata_items table

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`

_Importance: 4 · Confidence: 1_
