---
type: discovery
title: Search for agentmemory configuration and project registries
description: Scanning filesystem for agentmemory assets and project JSON files
resource: agentmemory://observation/obs_mtaj5r1z_c6f8eeca5c90
tags: ["filesystem discovery", "configuration management", "agentmemory", "project registry", "discovery"]
timestamp: 2026-08-26T20:12:20.660100+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

The agent performed a broad search to locate agentmemory configuration files, service PIDs, and project registry JSON files across the user's home directory. This was intended to map out the environment for the agentmemory service, but the command hit the default 60s timeout.

## Facts
- Agentmemory configuration directory found at /Users/davec/.agentmemory
- A workspace is located at /Users/davec/MCP_Local/agentmemory/agentmemory.code-workspace
- LaunchAgents configured at /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist
- Potential project registries identified in .tterm/state/projects.json and .hermes/webui/projects.json
- Command timed out after 60s during the deep filesystem search

## Concepts
- filesystem discovery
- configuration management
- agentmemory
- project registry

## Files
- `/Users/davec/.agentmemory`
- `/Users/davec/MCP_Local/agentmemory/agentmemory.code-workspace`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/.tterm/state/projects.json`
- `/Users/davec/.hermes/webui/projects.json`

_Importance: 4 · Confidence: 1_
