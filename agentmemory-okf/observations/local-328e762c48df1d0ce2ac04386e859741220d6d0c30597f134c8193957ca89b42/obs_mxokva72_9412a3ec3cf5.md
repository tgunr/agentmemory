---
type: file_write
title: Create LaunchAgents reload script
description: Writing a bash script to manage macOS LaunchAgents
resource: agentmemory://observation/obs_mxokva72_9412a3ec3cf5
tags: ["macOS LaunchAgents", "launchctl", "bash scripting", "process management", "file_write"]
timestamp: 2026-12-15T10:47:47.294109+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 5
confidence: 1
---
# Summary

A bash script was created to automate the reloading of macOS LaunchAgents. The script handles specific duplicate agents first and performs a bulk reload of all other agents while specifically avoiding the gateway agent that hosts the current session.

## Facts
- Script path: /tmp/reload-launchagents.sh
- Functionality: Reloads user LaunchAgents in two phases (duplicates/backups first, then all remaining)
- Uses launchctl unload/load to restart services
- Skips any plist matching '*gateway*' to prevent session interruption
- Logs results to /tmp/launchagents-reload.log

## Concepts
- macOS LaunchAgents
- launchctl
- bash scripting
- process management

## Files
- `/tmp/reload-launchagents.sh`

_Importance: 5 · Confidence: 1_
