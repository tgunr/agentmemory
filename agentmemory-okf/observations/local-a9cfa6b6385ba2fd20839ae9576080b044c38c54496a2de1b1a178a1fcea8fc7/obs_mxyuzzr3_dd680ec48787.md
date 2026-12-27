---
type: CommandRun
title: Plex metadata update activity monitored via API
description: Terminal command polled Plex Media Server activities endpoint for ~6 minutes
resource: agentmemory://observation/obs_mxyuzzr3_dd680ec48787
tags: ["Plex Media Server metadata scanning", "X-Plex-Token API authentication", "Plex activities endpoint polling", "commandrun"]
timestamp: 2026-12-22T15:29:04.959683+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command extracted a Plex authentication token from the server's Preferences.xml file, then repeatedly queried the Plex activities API to monitor ongoing metadata updates. The command successfully captured approximately 6 minutes of scanning activity showing various music artists and albums being processed, all in "Updating Metadata" state. This demonstrates routine operational monitoring of Plex library maintenance using the local API with token-based authentication.

## Facts
- Extracted PlexOnlineToken from /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml using sudo grep
- Polled http://127.0.0.1:32400/activities?X-Plex-Token=$TOK every 30 seconds for up to 12 iterations
- Command ran for 360620 ms (~6 minutes), exit code 0, no error
- Output showed "Updating Metadata" titles for artists/albums including Foo Fighters, Fleetwood Mac, Genesis, Green Day, Genesis, Michael Jackson, k.d. lang, and others from 09:23:04 to 09:28:34
- HTML entities appeared in titles (e.g., &, ') indicating raw XML/HTML attribute values from the API

## Concepts
- Plex Media Server metadata scanning
- X-Plex-Token API authentication
- Plex activities endpoint polling

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
