---
type: CommandRun
title: Plex media library metadata query via API and SQLite
description: Post-tool-call observation from terminal command
resource: agentmemory://observation/obs_mxyvcswp_34b4776a866a
tags: ["Plex Media Server", "SQLite database", "REST API", "metadata extraction", "privilege escalation", "music library", "commandrun"]
timestamp: 2026-12-22T15:39:02.617753+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

The agent ran a privileged terminal command that read the Plex authentication token from Preferences.xml, called the local Plex API for track metadata, and directly queried the Plex library SQLite database. It confirmed the local music library structure including track "Storm in my heart" and its parent album/artist relationships. The operation was auto-approved despite a sudo privilege escalation warning.

## Facts
- Tool: terminal, status ok, duration 1232ms, exit code 0, no error
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Queried Plex API at http://127.0.0.1:32400/library/metadata/2259877?X-Plex-Token=$TOK returning Track "Storm in my heart" ratingKey 2259877
- Queried SQLite database com.plexapp.plugins.library.db for metadata_items 2259877, 2259898, 2259983, 2259984 and albums 2259867, 2259876
- Track file path: /alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3, MP3 stereo 229kbps 48000Hz
- Related tracks: 2259898 "A beautiful sin", 2259983 "The night my heart found you", 2259984 "I'm Yours"; parent album 2259876; artist 47816 "Various Artists"
- Command flagged for sudo combined-flag privilege escalation and auto-approved

## Concepts
- Plex Media Server
- SQLite database
- REST API
- metadata extraction
- privilege escalation
- music library

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db`
- `/alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3`

_Importance: 5 · Confidence: 1_
