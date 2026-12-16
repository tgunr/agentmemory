---
type: discovery
title: Search results for start-ollama.sh
description: Identifying location and usage of Ollama startup script
resource: agentmemory://observation/obs_mtg6f7x1_bd641af31d80
tags: ["macOS LaunchAgent", "Ollama configuration", "service management", "process conflict resolution", "discovery"]
timestamp: 2026-08-30T19:02:24.460104+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 5
confidence: 1
---
# Summary

The search identified the exact path of the Ollama startup script and its integration with macOS LaunchAgents. It also revealed historical context regarding attempts to manage the Ollama daemon and resolve port conflicts between the desktop app and the manual shell script service.

## Facts
- The script is located at `/Users/davec/.ollama/start-ollama.sh`
- The script was modified to change OLLAMA_KEEP_ALIVE from 15m to 24h
- A LaunchAgent `net.polymicro.ollama.plist` is used to execute this script at startup
- Conflicts exist between the standard Ollama.app (Electron) and the `start-ollama.sh` service over port 11434

## Concepts
- macOS LaunchAgent
- Ollama configuration
- service management
- process conflict resolution

## Files
- `/Users/davec/.ollama/start-ollama.sh`
- `~/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 5 · Confidence: 1_
