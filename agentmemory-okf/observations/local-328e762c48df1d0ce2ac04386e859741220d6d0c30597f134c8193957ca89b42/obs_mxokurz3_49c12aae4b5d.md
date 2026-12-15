---
type: file_write
title: Create launchagent reload script
description: Bash script to reload macOS LaunchAgents
resource: agentmemory://observation/obs_mxokurz3_49c12aae4b5d
tags: ["macOS LaunchAgents", "launchctl", "bash scripting", "process management", "file_write"]
timestamp: 2026-12-15T10:47:23.679670+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

A bash script was written to automate the reloading of macOS LaunchAgents. It handles specific edge cases for duplicates and ensures the critical ai.hermes.gateway.plist is not interrupted abruptly.

## Facts
- Script targets ~/Library/LaunchAgents
- Phase 1 reloads specific duplicate/backed-up agents: com.github.agentmemory.plist and com.davec.ollama-lan.plist
- Phase 2 reloads all remaining .plist files in the directory
- ai.hermes.gateway.plist is explicitly skipped to allow for a drain-aware restart later
- Logs activity to /tmp/launchagents-reload.log

## Concepts
- macOS LaunchAgents
- launchctl
- bash scripting
- process management

## Files
- `/tmp/reload-launchagents.sh`

_Importance: 5 · Confidence: 1_
