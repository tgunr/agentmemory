---
type: CommandRun
title: Plex Media Server detection check on macOS
description: Searched app support, Applications, processes, and port 32400
resource: agentmemory://observation/obs_mxyssvbn_ab65f19f617e
tags: ["Plex Media Server", "macOS Application Support directory", "TCP port 32400", "pgrep / lsof process discovery", "commandrun"]
timestamp: 2026-12-22T14:27:33.395894+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command probed for Plex Media Server installation on macOS. The server data directory is absent, but Plex client apps are installed and a PlexMobile process is actively listening on port 32400, suggesting Plex Mobile is running rather than the full Media Server.

## Facts
- Command checked /Users/davec/Library/Application Support/Plex Media Server — does not exist
- Installed Plex apps: Plex.app, Plex Dash.app, Plexamp.app in /Applications
- Process PlexMobile (PID 72393) is running and listening on TCP 127.0.0.1:32400
- Plex default port 32400 is occupied by the mobile app process

## Concepts
- Plex Media Server
- macOS Application Support directory
- TCP port 32400
- pgrep / lsof process discovery

## Files
- `/Users/davec/Library/Application Support/Plex Media Server`
- `/Applications/Plex.app`
- `/Applications/Plex Dash.app`
- `/Applications/Plexamp.app`

_Importance: 5 · Confidence: 1_
