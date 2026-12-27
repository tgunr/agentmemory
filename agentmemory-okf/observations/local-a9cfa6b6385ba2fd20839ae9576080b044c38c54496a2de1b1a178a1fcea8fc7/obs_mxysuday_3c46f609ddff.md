---
type: CommandRun
title: Plex API query for rock/jukebox media items
description: Extracted Plex token and searched library section 6 for matching titles
resource: agentmemory://observation/obs_mxysuday_3c46f609ddff
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "media library search", "commandrun"]
timestamp: 2026-12-22T14:28:43.354576+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex authentication token from the Preferences.xml file and used it to query the Plex Media Server API for media items in library section 6 whose titles contain 'rock', 'jukebox', or 'juk'. The search returned three matches: Love and Rockets (15005), Red Rockers (20540), and Toad The Wet Sprocket (3674). The command was auto-approved due to a previously saved 'always' approval for script execution via -c flags.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- Queried http://127.0.0.1:32400/library/sections/6/all?type=8 with X-Plex-Token header
- Results: ratingKey 15005 'Love and Rockets', 20540 'Red Rockers', 3674 'Toad The Wet Sprocket'
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval
- Exit code 0, duration 1062ms, no errors

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- media library search

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
