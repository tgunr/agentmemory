---
type: CommandRun
title: Plex Media Server metadata and thumb diagnostics
description: Terminal command querying local Plex API at 127.0.0.1:32400
resource: agentmemory://observation/obs_mxyx8asn_5e39bc88f149
tags: ["Plex Media Server API", "X-Plex-Token authentication", "REST API diagnostics", "Plex", "commandrun"]
timestamp: 2026-12-22T16:31:31.751577+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command extracted a Plex authentication token from the server preferences file and queried the local Plex Media Server API. It verified that the posters endpoint for artist 2260018 is empty, multiple album thumbs return 404, and confirmed artist metadata including the MusicBrainz identifier for "Rockin' Jukebox" in the Music library section.

## Facts
- Tool: terminal, duration: 866ms, exit code: 0, no error
- Plex token extracted via sudo grep from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- POSTERS endpoint for metadata 2260018 returned empty MediaContainer size="0"
- Album thumbs for IDs 2260090, 2260120, 2260240 all returned HTTP 404 (85 bytes)
- Artist metadata for ratingKey 2260018 returned: title "Rockin' Jukebox", type artist, MusicBrainz GUID mbid://ab8f7153-96a4-407d-b1ff-10c6d370a6cb, library section ID 6 "Music"
- Command used curl with X-Plex-Token authentication, 30s timeout per request

## Concepts
- Plex Media Server API
- X-Plex-Token authentication
- REST API diagnostics
- Plex

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
