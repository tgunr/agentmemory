---
type: CommandRun
title: Plex API token extraction and metadata query for Rockin' Jukebox
description: Verified Plex library metadata matches on-disk music files and backup
resource: agentmemory://observation/obs_mxyxb2sv_976b5d075225
tags: ["Plex API", "Plex Media Server", "X-Plex-Token authentication", "Plex metadata library", "Plex Media Server", "commandrun"]
timestamp: 2026-12-22T16:33:41.359836+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted the Plex Media Server authentication token from Preferences.xml, then used it to query the Plex API for artist and album metadata. The API responses confirmed the Rockin' Jukebox artist and the Almost have it all album exist in the library, and on-disk listing showed 118 files in both the source and backup directories, verifying consistency between the Plex library, disk files, and backup.

## Facts
- Plex token extracted via sudo grep from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Plex API at 127.0.0.1:32400 queried with X-Plex-Token for artist ratingKey 2260018 and album ratingKey 2260119
- Artist: Rockin' Jukebox (type=artist, guid=plex://artist/6a5dd927569fa95651325031)
- Album: Almost have it all (type=album, parentRatingKey=2260018, year=2026, parentTitle=Rockin' Jukebox)
- /alpha/media/music/Rockin Jukebox contains 118 items; Maria/ subdir contains cover.jpg and Maria.mp3
- /alpha/media/archive/Rockin Jukebox (untagged backup 2026-12-22) contains 118 items matching the source directory
- Command completed with exit_code 0, no error

## Concepts
- Plex API
- Plex Media Server
- X-Plex-Token authentication
- Plex metadata library
- Plex Media Server

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/alpha/media/music/Rockin Jukebox/`
- `/alpha/media/archive/Rockin Jukebox (untagged backup 2026-12-22)/`

_Importance: 5 · Confidence: 1_
