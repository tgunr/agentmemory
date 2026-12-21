---
type: CommandRun
title: Diagnostic check of agentmemory REST and iii-engine ports
description: Verified running services and listening sockets on localhost
resource: agentmemory://observation/obs_mtbkjs2r_f99827a6bcc5
tags: ["agentmemory REST", "iii-engine", "listening socket", "node process", "port diagnostic", "commandrun"]
timestamp: 2026-08-27T13:39:00.960025+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

A shell command probed ports 3111 and 49134, listed matching processes, and checked TCP listeners. Both services are reachable (404 and 400 respectively), confirming agentmemory REST and iii-engine are running, with the iii process holding both listening sockets. Several standalone.mjs node instances and their watchdog supervisors are active under user davec.

## Facts
- Port 3111 (agentmemory REST) responds with HTTP 404
- Port 49134 (iii-engine) responds with HTTP 400
- Multiple node processes run /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Python mcp_stdio_watchdog.py processes supervise standalone.mjs instances
- Listening socket: 127.0.0.1:3111 owned by process iii (PID 52322)
- Listening socket: *:49134 owned by process iii (PID 52322)

## Concepts
- agentmemory REST
- iii-engine
- listening socket
- node process
- port diagnostic

## Files
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 4 · Confidence: 1_
