---
type: CommandRun
title: Plex Preferences.xml read attempt denied by permissions
description: Terminal command tried to extract Plex token and query library sections via localhost:32400
resource: agentmemory://observation/obs_mxystp51_3d0b367cdaa9
tags: ["Plex Media Server", "Preferences.xml", "PlexOnlineToken", "Plex API library sections", "permission denied", "commandrun"]
timestamp: 2026-12-22T14:28:12.037198+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read Plex Media Server Preferences.xml to extract PlexOnlineToken, FriendlyName, machineIdentifier, and MyPlexUsername, then query library sections via the Plex API on localhost:32400. The operation failed because the user lacked permission to read Preferences.xml, producing three "Permission denied" messages. The shell exited with code 0, and the command had been pre-approved under an 'always' rule.

## Facts
- Command targeted /var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml
- All grep operations returned "Permission denied"
- Exit code was 0 despite grep failures
- Command was auto-approved via a saved 'always' approval for script execution
- Duration was 898ms; status ok, no error message
- Second stage would have used extracted PlexOnlineToken to query http://127.0.0.1:32400/library/sections

## Concepts
- Plex Media Server
- Preferences.xml
- PlexOnlineToken
- Plex API library sections
- permission denied

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 4 · Confidence: 1_
