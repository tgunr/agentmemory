---
type: CommandRun
title: Verify watchdog process hierarchy
description: Checking parent-child relationship of imcp-server and watchdog wrapper
resource: agentmemory://observation/obs_mt2xptfl_1b8a87c61e10
tags: ["process supervision", "watchdog pattern", "parent-child process relationship", "MCP (Model Context Protocol)", "commandrun"]
timestamp: 2026-08-21T12:37:42.079034+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The user executed a ps command to validate that the watchdog wrapper is correctly supervising the imcp-server process. The output confirms the watchdog is the immediate parent of the server process, indicating the wrapper is functioning as intended.

## Facts
- PID 47102 is the watchdog process: /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py
- PID 47102 has PPID 47033
- PID 47106 is the target process: /Applications/iMCP.app/Contents/MacOS/imcp-server
- PID 47106 is correctly parented by the watchdog (PID 47102)

## Concepts
- process supervision
- watchdog pattern
- parent-child process relationship
- MCP (Model Context Protocol)

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Applications/iMCP.app/Contents/MacOS/imcp-server`

_Importance: 5 · Confidence: 1_
