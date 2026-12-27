---
type: CommandRun
title: agentmemory service status check via launchctl, pgrep, and port probe
description: Verified launchctl entry, running processes, and HTTP response on port 3111
resource: agentmemory://observation/obs_mt5jqsut_b7cb171deca0
tags: ["launchctl service management", "process monitoring with pgrep", "HTTP port probe with curl", "agentmemory standalone service", "commandrun"]
timestamp: 2026-08-23T08:29:51.891423+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command confirmed the agentmemory service is registered under launchctl (com.github.agentmemory), multiple watchdog and node processes are running standalone.mjs, and port 3111 is accepting connections returning HTTP 404 on the root path. This verifies the service infrastructure is active.

## Facts
- launchctl entry exists: com.github.agentmemory with PID 1301
- PID 1301 is /Users/davec/.local/bin/iii --config /Users/davec/MCP_Local/agentmemory/iii-config.yaml
- Multiple mcp_stdio_watchdog.py processes watch /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs (PIDs 5891, 12065, 16125)
- Node processes run standalone.mjs (PIDs 5896, 12070, 16137)
- Port 3111 responds HTTP 404 in 0.001206s, indicating the server is reachable

## Concepts
- launchctl service management
- process monitoring with pgrep
- HTTP port probe with curl
- agentmemory standalone service

## Files
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
