---
type: CommandRun
title: Queried Plex Media Server for track and album metadata
description: Terminal command extracted Plex token, looked up track "Maria" via SQLite, and fetched metadata via Plex API
resource: agentmemory://observation/obs_mxyy5oy9_716c5ee998fa
tags: ["Plex Media Server API", "SQLite metadata database query", "Plex authentication token extraction", "メディアライブラリ取得", "commandrun"]
timestamp: 2026-12-22T16:57:29.745518+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A shell command retrieved a Plex authentication token from Preferences.xml, queried the Plex library SQLite database for the track titled "Maria" under parent ID 2260018, then used the Plex API to fetch XML metadata for both the track (2260188) and its parent album (2260187). The results confirm the track is an MP3 file located at /alpha/media/music/Rockin Jukebox/Maria/Maria.mp3 within the Music library section.

## Facts
- Command completed successfully with status ok in 2197 ms
- Plex token extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- SQLite database queried: /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db
- Track "Maria" found with ratingKey 2260188, parent album ratingKey 2260187, grandparent artist ratingKey 2260018
- Artist is "Rockin' Jukebox" (2260018), album is "Maria" (2260187), parent year 2026
- Track file path: /alpha/media/music/Rockin Jukebox/Maria/Maria.mp3, size 6716475 bytes
- Media format: MP3, 251 kbps, 48000 Hz, stereo, duration 205632 ms
- Plex library section ID 6 titled "Music"
- API endpoint used: http://127.0.0.1:32400/library/metadata/{id}?X-Plex-Token=$TOK

## Concepts
- Plex Media Server API
- SQLite metadata database query
- Plex authentication token extraction
- メディアライブラリ取得

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music/Rockin Jukebox/Maria/Maria.mp3`

_Importance: 4 · Confidence: 1_
