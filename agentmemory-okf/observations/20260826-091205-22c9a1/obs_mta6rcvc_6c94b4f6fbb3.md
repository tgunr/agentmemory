---
type: CommandRun
title: Investigate Unix sockets and signal handlers
description: Checking gateway connectivity and configuration reload mechanisms
resource: agentmemory://observation/obs_mta6rcvc_6c94b4f6fbb3
tags: ["unix domain sockets", "signal handling", "SIGHUP", "MCP reload", "asyncio signal handlers", "commandrun"]
timestamp: 2026-08-26T14:25:13.700666+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The user investigated how the gateway communicates via Unix sockets and how it handles configuration reloads or signals. This identifies the primary socket path and reveals that MCP reloads are tied to specific signal handlers and async methods.

## Facts
- The gateway uses a unix socket located at /Users/davec/.hermes/gateway.sock
- grep search found signal handling logic in ./gateway/shutdown_forensics.py and ./gateway/run.py
- ./gateway/run.py contains an async method _execute_mcp_reload(self, event: MessageEvent)
- The system uses signal.SIGUSR1 for a restart_signal_handler in run.py

## Concepts
- unix domain sockets
- signal handling
- SIGHUP
- MCP reload
- asyncio signal handlers

## Files
- `/Users/davec/.hermes/gateway.sock`
- `./gateway/run.py`
- `./gateway/shutdown_forensics.py`
- `./gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
