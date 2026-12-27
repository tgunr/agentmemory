---
type: CommandRun
title: Plex API artist poster upload and artist search
description: Authenticated to local Plex Media Server and updated metadata for Rockin' Jukebox artist
resource: agentmemory://observation/obs_mxyyggsp_e1b716666fcc
tags: ["Plex Media Server API", "Plex token authentication", "library metadata upload", "artist search", "commandrun"]
timestamp: 2026-12-22T17:05:52.393961+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A shell command authenticated to the local Plex Media Server by extracting the PlexOnlineToken from Preferences.xml, then uploaded channel_avatar.jpg as a poster for artist ratingKey 2260255 (Rockin' Jukebox), downloaded the generated thumbnail, and enumerated all music artists in section 6 matching "jukebox" or "various artists" to confirm the target and related entries.

## Facts
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- POSTed /tmp/rj_thumbs/channel_avatar.jpg to http://127.0.0.1:32400/library/metadata/2260255/posters with X-Plex-Token header; response HTTP 200
- Downloaded artist thumb from /library/metadata/2260255/thumb; response HTTP 200, image/jpeg, 121497 bytes saved to /tmp/final_artist_thumb.jpg
- Queried library section 6 (type=8) for artists; found ratingKey 2260255 "Rockin' Jukebox" and three "Various Artists" entries (47816, 12360, 12083)
- Command duration 5184ms, exit code 0, auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- Plex Media Server API
- Plex token authentication
- library metadata upload
- artist search

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/tmp/rj_thumbs/channel_avatar.jpg`
- `/tmp/final_artist_thumb.jpg`

_Importance: 5 · Confidence: 1_
