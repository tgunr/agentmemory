---
type: CommandRun
title: Checked Plex processes and configuration files on macOS
description: Terminal command to locate running Plex instances and Plex-related preferences
resource: agentmemory://observation/obs_mxyy46tw_069b5b006ab1
tags: ["macOS process inspection", "Plex Media Server", "plist preferences", "commandrun"]
timestamp: 2026-12-22T16:56:19.604157+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect running Plex processes and locate Plex configuration files on a macOS system. The search found a running PlexMobile.app process but no Plex Media Server Application Support directory, while discovering com.plexapp.plex.plist in the user preferences folder. This indicates Plex mobile components are present but the server application support data is absent from the expected location.

## Facts
- Command searched for Plex processes using ps aux, grep, awk, sorted unique output, then checked Application Support and Preferences directories
- Found running process: PlexMobile.app at /private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/X/E6B06EFC-B9A7-53C5-8241-78CF5A8F5235/d/Wrapper/PlexMobile.app/PlexMobile
- /Users/davec/Library/Application Support/Plex Media Server directory does not exist
- Found com.plexapp.plex.plist in ~/Library/Preferences/
- Command completed successfully with exit code 0 in 1053ms

## Concepts
- macOS process inspection
- Plex Media Server
- plist preferences

## Files
- `/Users/davec/Library/Preferences/com.plexapp.plex.plist`
- `/private/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/X/E6B06EFC-B9A7-53C5-8241-78CF5A8F5235/d/Wrapper/PlexMobile.app/PlexMobile`

_Importance: 4 · Confidence: 1_
