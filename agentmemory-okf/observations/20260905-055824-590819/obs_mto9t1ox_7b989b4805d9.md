---
type: FileRead
title: Read Ollama LaunchAgent plist configuration
description: macOS LaunchAgent for starting Ollama LAN service
resource: agentmemory://observation/obs_mto9t1ox_7b989b4805d9
tags: ["macOS LaunchAgent", "plist configuration", "Ollama LAN service", "fileread"]
timestamp: 2026-09-05T10:59:17.836933+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 2
confidence: 1
---
# Summary

Read a macOS LaunchAgent plist that starts the Ollama LAN service via a shell script at load and keeps it alive. The agent runs /Users/davec/.ollama/start-ollama.sh with a 5-second throttle interval and logs output to the user's Library/Logs directory.

## Facts
- Path: /Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist
- Label: com.davec.ollama-lan
- Executes /bin/bash /Users/davec/.ollama/start-ollama.sh
- RunAtLoad and KeepAlive are both true
- ThrottleInterval is 5 seconds
- Standard output logged to /Users/davec/Library/Logs/ollama-lan.out.log
- Standard error logged to /Users/davec/Library/Logs/ollama-lan.err.log
- File size: 869 bytes, 28 lines, not truncated

## Concepts
- macOS LaunchAgent
- plist configuration
- Ollama LAN service

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`

_Importance: 2 · Confidence: 1_
