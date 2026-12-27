---
type: CommandRun
title: Plex artist art POST returns 404 for metadata ID 2260018
description: Terminal command extracting Plex token and testing artist thumbnail/art endpoints
resource: agentmemory://observation/obs_mxyx6d5a_01d664fda50a
tags: ["Plex Media Server API", "Plex artist metadata", "HTTP 404 Not Found", "PlexOnlineToken authentication", "commandrun"]
timestamp: 2026-12-22T16:30:01.486209+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

An attempt to upload artist art via the Plex Media Server API failed with 404 responses on both the POST art endpoint and subsequent GET requests for thumb and art. Metadata ID 2260018 either does not exist or does not support art/thumb modification. The Plex token was successfully extracted from Preferences.xml before the API calls.

## Facts
- Plex Media Server running locally on http://127.0.0.1:32400
- PlexOnlineToken extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- POST image/jpeg to /library/metadata/2260018/art returned HTTP 404 Not Found
- GET /library/metadata/2260018/thumb returned HTTP 404 text/html 85 bytes
- GET /library/metadata/2260018/art returned HTTP 404 text/html 85 bytes
- Command completed in 3736ms with exit code 0, no tool error

## Concepts
- Plex Media Server API
- Plex artist metadata
- HTTP 404 Not Found
- PlexOnlineToken authentication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/rj_thumbs/channel_avatar.jpg`
- `/tmp/chk_artist.jpg`
- `/tmp/chk_artist_art.jpg`

_Importance: 5 · Confidence: 1_
