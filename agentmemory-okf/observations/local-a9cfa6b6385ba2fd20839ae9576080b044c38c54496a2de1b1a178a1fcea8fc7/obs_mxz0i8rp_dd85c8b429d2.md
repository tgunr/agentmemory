---
type: CommandRun
title: Plex API metadata reconnaissance via extracted auth token
description: Terminal command queried local Plex Media Server on port 32400 for music library items
resource: agentmemory://observation/obs_mxz0i8rp_dd85c8b429d2
tags: ["Plex Media Server API", "Plex authentication token", "Plex library metadata", "Plex library section", "commandrun"]
timestamp: 2026-12-22T18:03:14.533146+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command extracted a PlexOnlineToken from the Plex Media Server Preferences.xml file and used it to make three authenticated curl requests to the local Plex API. The requests fetched metadata for album 2595 ("Kill Bill Vol. 1 Original Soundtrack"), artist 1601 ("Three Dog Night"), and counted 402 child albums under that artist, all within the "Music" library section (ID 6). This indicates reconnaissance or data gathering against a locally hosted Plex media server.

## Facts
- Plex authentication token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Queried http://127.0.0.1:32400/library/metadata/2595 returning album "Kill Bill Vol. 1 Original Soundtrack (PA Version)" (parent artist 1601 "Three Dog Night", year 1966, library section ID 6 "Music")
- Queried artist metadata for ratingKey 1601 "Three Dog Night" in library section 6 "Music"
- Counted 402 children (Directory entries) under artist 1601 via /library/metadata/1601/children
- Command completed successfully with exit_code 0, no error; duration 753ms

## Concepts
- Plex Media Server API
- Plex authentication token
- Plex library metadata
- Plex library section

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
