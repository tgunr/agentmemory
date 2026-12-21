---
type: CommandRun
title: Check basic-memory MCP tools and server status
description: Diagnostic command run by user davec to inspect basic-memory MCP server
resource: agentmemory://observation/obs_mt4dst82_393d0ee638f5
tags: ["MCP server", "basic-memory", "permission denied", "ポート確認", "commandrun"]
timestamp: 2026-08-22T12:55:41.806382+00:00
source: agentmemory
session_id: 20260822_074946_306990
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic to check basic-memory's MCP tools and whether its server is running on ports 3112/3113. The basic-memory binary failed to start due to a permission denied error reading its config file, which references /Volumes/Work. No basic-memory process is running; the ports in use belong to unrelated services (ksysguard and a node auth server).

## Facts
- Command `/Users/davec/.local/bin/basic-memory mcp --help` failed with: Error: failed to load config from /Users/davec/.basic-memory/config.json [Errno 13] Permission denied: '/Volumes/Work'
- Port 3112 shows localhost:ksysguard listening (PID 1301, user davec), not basic-memory
- Port 3113 shows localhost:cs-auth-svr listening via node (PID 1841, user davec), not basic-memory
- No basic-memory process found; ps output only shows the hermes agent wrapper script
- Config file path: /Users/davec/.basic-memory/config.json; binary path: /Users/davec/.local/bin/basic-memory

## Concepts
- MCP server
- basic-memory
- permission denied
- ポート確認

## Files
- `/Users/davec/.local/bin/basic-memory`
- `/Users/davec/.basic-memory/config.json`

_Importance: 4 · Confidence: 1_
