---
type: CommandRun
title: Plex server identity and preferences queried
description: Local Plex Media Server on port 32400
resource: agentmemory://observation/obs_mxysszfp_bedcfd0174ab
tags: ["Plex Media Server", "local server discovery", "macOS plist preferences", "commandrun"]
timestamp: 2026-12-22T14:27:38.725600+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command queried the local Plex Media Server identity endpoint and enumerated Plex-related macOS preference files. The server is running version 1.29.0.6244 with machine identifier 3158F88B-B7F2-4153-978A-C2CC5E689ACD on port 32400, and a preferences plist exists at /Users/davec/Library/Preferences/com.plexapp.plex.plist.

## Facts
- Plex Media Server responded at http://127.0.0.1:32400/identity with machineIdentifier 3158F88B-B7F2-4153-978A-C2CC5E689ACD
- Plex version is 1.29.0.6244-819d3678c
- Preferences file found at /Users/davec/Library/Preferences/com.plexapp.plex.plist
- Command ran via terminal tool on user device with 469ms duration and exit code 0

## Concepts
- Plex Media Server
- local server discovery
- macOS plist preferences

## Files
- `/Users/davec/Library/Preferences/com.plexapp.plex.plist`

_Importance: 4 · Confidence: 1_
