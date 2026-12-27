---
type: CommandRun
title: Fetched Plex library metadata for track and album
description: Extracted PlexOnlineToken and queried local Plex API for track 2260090 and album 2260229
resource: agentmemory://observation/obs_mxyx94wd_58fa51b65b7a
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "library metadata query", "commandrun"]
timestamp: 2026-12-22T16:32:10.765628+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the Plex authentication token from the server Preferences.xml file and used it to query the local Plex Media Server API. It retrieved XML metadata for track 2260090 ("A life of love") and album 2260229 ("Leave One Light On"), both under artist "Rockin' Jukebox" in the Music library section. The operation succeeded, confirming access to Plex library metadata via the local API.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using grep and cut
- Queried http://127.0.0.1:32400/library/metadata/2260090 with X-Plex-Token header to retrieve track metadata
- Track 2260090 is titled "A life of love", type track, parentRatingKey 2260089, grandparentRatingKey 2260018 (artist "Rockin' Jukebox")
- Queried http://127.0.0.1:32400/library/metadata/2260229 with X-Plex-Token header to retrieve album metadata
- Album 2260229 is titled "Leave One Light On", type album, year 2026, leafCount 1, addedAt 1797956724
- Both resources belong to Music library section ID 6 with UUID 9721b704-ce27-411d-9fdd-d8a9cfbbe50a
- Command completed successfully with exit code 0 and duration 1725ms

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- library metadata query

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
