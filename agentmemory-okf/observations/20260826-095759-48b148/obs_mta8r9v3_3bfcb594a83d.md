---
type: CommandRun
title: Inspect Ollama LaunchAgents
description: Checking status of disabled Ollama plist files
resource: agentmemory://observation/obs_mta8r9v3_3bfcb594a83d
tags: ["macOS LaunchAgents", "plist", "launchctl", "ollama", "commandrun"]
timestamp: 2026-08-26T15:21:09.014598+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

The user inspected two macOS LaunchAgent plist files related to Ollama. Both files are explicitly disabled and the service com.davec.ollama-lan is not currently loaded in the user's GUI domain.

## Facts
- com.davec.ollama-lan.plist.disabled is configured to run /usr/local/bin/ollama serve
- com.davec.ollama-lan.plist.disabled has <key>Disabled</key> set to <true/>
- net.polymicro.ollama.plist is also configured to run /usr/local/bin/ollama serve and is disabled
- launchctl failed to find a loaded service for com.davec.ollama-lan

## Concepts
- macOS LaunchAgents
- plist
- launchctl
- ollama

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist.disabled`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 4 · Confidence: 1_
