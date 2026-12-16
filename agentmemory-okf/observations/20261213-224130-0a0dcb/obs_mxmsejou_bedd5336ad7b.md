---
type: discovery
title: Locate agentmemory related files
description: Scanning filesystem for agentmemory configuration and logs
resource: agentmemory://observation/obs_mxmsejou_bedd5336ad7b
tags: ["filesystem discovery", "agentmemory", "MCP (Model Context Protocol)", "LaunchAgents", "discovery"]
timestamp: 2026-12-14T04:43:11.022453+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

The user executed a find command to locate all files and directories related to 'agentmemory'. This revealed the primary configuration directory, database location, log files, and MCP-related components.

## Facts
- Agentmemory configuration and data reside in /Users/davec/.agentmemory
- Database is located at /Users/davec/data/agentmemory/agentmemory.db
- LaunchAgents for agentmemory include com.github.agentmemory.plist
- Logs are stored in /Users/davec/.agentmemory/logs/
- MCP implementation found in /Users/davec/MCP_Local/agentmemory

## Concepts
- filesystem discovery
- agentmemory
- MCP (Model Context Protocol)
- LaunchAgents

## Files
- `/Users/davec/.agentmemory`
- `/Users/davec/data/agentmemory/agentmemory.db`
- `/Users/davec/MCP_Local/agentmemory`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`

_Importance: 4 · Confidence: 1_
