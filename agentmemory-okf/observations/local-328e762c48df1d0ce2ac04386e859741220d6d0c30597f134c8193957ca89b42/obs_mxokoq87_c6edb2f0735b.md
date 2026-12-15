---
type: CommandRun
title: Search for agentmemory launch agents
description: Investigating macOS LaunchAgents for agentmemory-related services
resource: agentmemory://observation/obs_mxokoq87_c6edb2f0735b
tags: ["macOS LaunchAgents", "plist files", "background services", "commandrun"]
timestamp: 2026-12-15T10:42:41.479570+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed a series of ls and find commands to locate any LaunchAgent plist files related to 'agentmemory'. This was done to identify active background services or scheduled tasks associated with the agentmemory project.

## Facts
- Found com.davec.agentmemory-logrotate.plist
- Found com.github.agentmemory.plist
- Found a backup file: com.github.agentmemory.plist.bak

## Concepts
- macOS LaunchAgents
- plist files
- background services

## Files
- `~/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/Library/LaunchAgents/com.github.agentmemory.plist.bak`

_Importance: 3 · Confidence: 1_
