---
type: CommandRun
title: Audit MCP processes and watchdog liveness
description: Checking process hierarchy for agentmemory-mcp and parent watchdogs
resource: agentmemory://observation/obs_mrtlqwnx_8106e1aa298b
tags: ["process hierarchy", "watchdog pattern", "MCP (Model Context Protocol)", "mcp_stdio_watchdog", "commandrun"]
timestamp: 2026-07-20T19:12:59.609445+00:00
source: agentmemory
session_id: 20260720_094317_18534f
importance: 5
confidence: 1
---
# Summary

The command audited the current process tree to identify active MCP servers and their watchdog wrappers. It confirmed that several core MCP services are running but noted that specific historical VS Code Kilo parent processes have terminated.

## Facts
- Multiple agentmemory-mcp instances are running under mcp_stdio_watchdog.py via agentmemory-wrapper.sh or npx @mcp_router/cli.
- Previous VS Code Kilo parent processes (15061, 54510, 17442) are all DEAD.
- Active watchdog hierarchies involve /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py.

## Concepts
- process hierarchy
- watchdog pattern
- MCP (Model Context Protocol)
- mcp_stdio_watchdog

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/Volumes/AI/Servers/agentmemory-kilo-hooks/agentmemory-wrapper.sh`

_Importance: 5 · Confidence: 1_
