---
type: CommandRun
title: Plex API metadata query failed with exit 127
description: Terminal command extracted Plex token and queried library metadata but errored on trailing 'curls' typo
resource: agentmemory://observation/obs_mxytln0u_f50bb1f4eef7
tags: ["Plex Media Server API", "shell script command not found exit 127", "PlexOnlineToken authentication", "commandrun"]
timestamp: 2026-12-22T14:49:55.662019+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A shell command attempted to read the PlexOnlineToken from the Plex Media Server preferences file and query the local Plex API for metadata items 2259876 and 2259877. The token extraction succeeded and both API calls returned XML before the command failed with exit 127 due to an invalid 'curls' command at the end. The responses revealed an album and track in the Music library section.

## Facts
- Command exited with code 127 (command not found), likely due to trailing 'curls' instead of 'curl'
- Plex token was successfully extracted from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Plex API at http://127.0.0.1:32400 returned XML for album ratingKey 2259876 ('Unknown Album]', Various Artists, Music section 6)
- Plex API returned XML for track ratingKey 2259877 ('Storm in my heart', MP3, 159720ms, 229kbps, file /alpha/media/music/Rockin Jukebox/01 - Storm in my heart.mp3)
- Task ID: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7

## Concepts
- Plex Media Server API
- shell script command not found exit 127
- PlexOnlineToken authentication

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
