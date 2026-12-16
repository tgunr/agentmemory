---
type: discovery
title: Process Tree and Wrapper Script Analysis
description: Investigating agentmemory-mcp launch mechanisms and process hierarchy
resource: agentmemory://observation/obs_mrtll6mu_48f9d62808b0
tags: ["process watchdog", "MCP (Model Context Protocol)", "launchd", "shell wrapper script", "REST API proxy", "discovery"]
timestamp: 2026-07-20T19:08:32.593689+00:00
source: agentmemory
session_id: 20260720_094317_18534f
importance: 7
confidence: 1
---
# Summary

The command successfully mapped the process tree, revealing that agentmemory-mcp instances are spawned via a watchdog script. The investigation also uncovered the wrapper script's logic, which enforces proxy mode for REST API communication and manages session persistence.

## Facts
- Processes are managed by mcp_stdio_watchdog.py
- Launch configuration resides in /Users/davec/Library/LaunchAgents/com.github.agentmemory.plist
- AGENTMEMORY_FORCE_PROXY=1 is set to route memory ops to a REST API (SQLite) instead of local KV
- The wrapper script /Volumes/AI/Servers/agentmemory-kilo-hooks/agentmemory-wrapper.sh handles session registration and service management
- The system uses a REST URL (defaulting to localhost:3111 or 10.1.2.1:3111) and Redis for state

## Concepts
- process watchdog
- MCP (Model Context Protocol)
- launchd
- shell wrapper script
- REST API proxy

## Files
- `/Volumes/AI/Servers/agentmemory-kilo-hooks/agentmemory-wrapper.sh`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
- `/Users/davec/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
