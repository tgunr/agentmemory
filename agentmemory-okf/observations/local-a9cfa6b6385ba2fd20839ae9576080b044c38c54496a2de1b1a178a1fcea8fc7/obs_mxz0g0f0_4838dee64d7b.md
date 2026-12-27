---
type: CommandRun
title: Plex album library data extracted via API
description: Ran terminal command to fetch Plex Media Server album listings
resource: agentmemory://observation/obs_mxz0g0f0_4838dee64d7b
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "XML library metadata extraction", "commandrun"]
timestamp: 2026-12-22T18:01:30.396094+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the Plex authentication token from the server preferences file, then used curl to query the Plex Media Server API for all albums in library section 6. The 7.9MB XML response was saved to /tmp/plex_albums_all.xml and parsed to show Directory entries containing album metadata such as ratingKey, title, parentTitle, studio, and summary.

## Facts
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried http://127.0.0.1:32400/library/sections/6/all?type=9 with X-Plex-Token header, saving 7,915,167 bytes to /tmp/plex_albums_all.xml
- Command completed successfully with exit_code 0 in 3441ms
- Sample album entries include ratingKey 43987 (empty title) and ratingKey 38904 (*NSYNC "No Strings Attached", studio Jive)
- Plex Media Server is running locally on port 32400; section 6 contains type=9 (album) media

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- XML library metadata extraction

## Files
- `/tmp/plex_albums_all.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
