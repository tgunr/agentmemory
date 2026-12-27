---
type: CommandRun
title: Plex artist art upload attempt via API
description: Terminal command interacting with Plex Media Server on localhost:32400
resource: agentmemory://observation/obs_mxyx9zae_fb2853d65040
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "library metadata artwork upload", "Plexメディアサーバー API", "commandrun"]
timestamp: 2026-12-22T16:32:50.150143+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell script extracted the Plex authentication token from the server preferences XML, verified no album thumbs exist in /tmp, then attempted to upload channel_avatar.jpg as artist art via Plex Media Server API endpoints. Only the POST to /posters endpoint succeeded (HTTP 200); POST to /art and /thumb, and PUT to /posters all returned 404 Not Found.

## Facts
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Unique md5 count of /tmp/c_*.jpg album thumbs: 0
- POST binary to /library/metadata/2260018/art returned HTTP 404
- POST binary to /library/metadata/2260018/posters returned HTTP 200 (success)
- POST binary to /library/metadata/2260018/thumb returned HTTP 404
- PUT to /library/metadata/2260018/posters returned HTTP 404
- Upload file used: /tmp/rj_thumbs/channel_avatar.jpg
- Command completed with exit code 0, no error

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- library metadata artwork upload
- Plexメディアサーバー API

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/rj_thumbs/channel_avatar.jpg`

_Importance: 5 · Confidence: 1_
