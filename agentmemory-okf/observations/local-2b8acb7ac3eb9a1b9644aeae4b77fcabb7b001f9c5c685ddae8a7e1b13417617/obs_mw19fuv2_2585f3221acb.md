---
type: CommandRun
title: Inspect Plex Server Configuration and Connectivity
description: Remote diagnostic via SSH on pve host
resource: agentmemory://observation/obs_mw19fuv2_2585f3221acb
tags: ["Plex Media Server", "Plex Token", "Remote Access configuration", "Plex Relay", "SSH remote execution", "commandrun"]
timestamp: 2026-11-03T22:29:27.411933+00:00
source: agentmemory
session_id: local-2b8acb7ac3eb9a1b9644aeae4b77fcabb7b001f9c5c685ddae8a7e1b13417617
importance: 5
confidence: 1
---
# Summary

The command executed remote diagnostics on the Plex server via SSH to extract configuration preferences and network visibility. It successfully retrieved the Plex Online Token and mapped the available connection endpoints, including local network addresses and remote relay status.

## Facts
- Plex Media Server directory is /var/lib/plexmediaserver/Library/Application Support/Plex Media Server
- Identified relevant preference keys: secureConnections, PublishServerOnPlexOnlineKey, ManualPortMappingMode, RelayEnabled
- External/Remote connection detected at 98.96.55.218:32400 and 198.58.116.125:8443 (Relay enabled)
- Remote URL plex.polymicro.net is configured for the server

## Concepts
- Plex Media Server
- Plex Token
- Remote Access configuration
- Plex Relay
- SSH remote execution

## Files
- `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml`

_Importance: 5 · Confidence: 1_
