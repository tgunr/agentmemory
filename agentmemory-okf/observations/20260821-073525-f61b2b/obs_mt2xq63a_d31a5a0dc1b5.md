---
type: CommandRun
title: Inspect iMCP process tree
description: Checking running processes for iMCP GUI and server components
resource: agentmemory://observation/obs_mt2xq63a_d31a5a0dc1b5
tags: ["process hierarchy", "watchdog pattern", "MCP server", "iMCP", "commandrun"]
timestamp: 2026-08-21T12:37:58.482293+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 3
confidence: 1
---
# Summary

The user executed a command to map the process hierarchy of the iMCP environment. This confirms that the GUI is active, a watchdog script is managing the MCP server, and a keep-alive script is running in the background.

## Facts
- PID 1288: keep-imcp-alive.sh (parent process)
- PID 1321: iMCP GUI application running
- PID 47102: mcp_stdio_watchdog.py (Hermes agent tool)
- PID 47106: imcp-server (child of watchdog)

## Concepts
- process hierarchy
- watchdog pattern
- MCP server
- iMCP

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`
- `/Applications/iMCP.app/Contents/MacOS/iMCP`
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Applications/iMCP.app/Contents/MacOS/imcp-server`

_Importance: 3 · Confidence: 1_
