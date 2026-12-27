---
type: CommandRun
title: Plex Media Server artist library extracted via API
description: Terminal command fetched Plex token and queried library section 6 for music artists
resource: agentmemory://observation/obs_mxysu8bi_1e843ddf1861
tags: ["Plex Media Server API", "PlexOnlineToken authentication", "library sections", "XML parsing with regex", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T14:28:36.894168+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command retrieved the Plex Media Server authentication token from its Preferences.xml file, then called the Plex API to list all artists in library section 6. The XML response was parsed with Python regex to extract ratingKey and title pairs, producing a catalog of roughly 60 music artists. The command executed successfully with no errors.

## Facts
- Command extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- curl requested http://127.0.0.1:32400/library/sections/6/all?type=8 with X-Plex-Token header
- Response was 9,077,652 bytes of XML; ~60 artist entries parsed via regex for ratingKey and title
- Sample artists include NSYNC (38903), Abba (5411), AC/DC (33648), Alice Cooper (33457), Louis Armstrong (multiple entries)
- Command exit code 0, no error; duration 1268ms
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval

## Concepts
- Plex Media Server API
- PlexOnlineToken authentication
- library sections
- XML parsing with regex
- terminal command execution

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
