---
type: CommandRun
title: Plex API queried for album and artist children metadata
description: Extracted Plex token from Preferences.xml and called Plex Media Server REST endpoints
resource: agentmemory://observation/obs_mxyygqfj_f14c09e5f84b
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "library metadata children endpoint", "commandrun"]
timestamp: 2026-12-22T17:06:04.879975+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A shell command extracted the Plex authentication token from the server Preferences.xml file and used it to query the Plex Media Server REST API. It retrieved album children for metadata ID 2260256 (118 tracks under "Rockin' Jukebox") and verified artist ID 2260255 has exactly one Directory child. The operation succeeded in 1226ms with no errors.

## Facts
- PlexOnlineToken extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep and cut
- Album ID 2260256 children endpoint returned 118 Track elements
- First three album tracks: "Storm in my heart" (index 1), "Only You Tonight (My Heart Won't Lie)" (index 2), "When I hold you" (index 3)
- Album grandparent title is "Rockin' Jukebox", parent title is "Rockin Jukebox"
- Artist ID 2260255 children endpoint returned 1 Directory element
- Command completed successfully with exit code 0 after 1226ms

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- library metadata children endpoint

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
