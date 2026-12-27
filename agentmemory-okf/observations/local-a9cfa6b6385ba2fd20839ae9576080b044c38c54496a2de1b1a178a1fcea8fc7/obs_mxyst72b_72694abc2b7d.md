---
type: discovery
title: Plex Media Server detected running on host
description: Terminal reconnaissance found active Plex processes and installation directory
resource: agentmemory://observation/obs_mxyst72b_72694abc2b7d
tags: ["Plex Media Server", "media server installation detection", "discovery"]
timestamp: 2026-12-22T14:27:48.611168+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A terminal command was run to detect Plex Media Server installations. The output confirmed Plex is installed natively at /var/lib/plexmediaserver with multiple related processes active, including the main server, DLNA server, tuner service, and plug-ins. No containerized Plex instances were found via docker or podman.

## Facts
- Plex Media Server is installed at /var/lib/plexmediaserver with binaries in /usr/lib/plexmediaserver
- Running Plex processes include Plex Media Server (PID 177043), Plex DLNA Server (PID 177399), Plex Tuner Service (PID 177404), and plug-in processes for System and IMDB agents
- Plex version is 1.43.5.11079-b3b13e506
- No Docker or Podman containers are running; Plex is running natively on the host

## Concepts
- Plex Media Server
- media server installation detection

## Files
- `/var/lib/plexmediaserver`
- `/usr/lib/plexmediaserver`

_Importance: 5 · Confidence: 1_
