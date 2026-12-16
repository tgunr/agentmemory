---
type: CommandRun
title: Inspect agentmemory-mcp process hierarchy and session
description: Debugging process management and watchdog chains for MCP instances
resource: agentmemory://observation/obs_mrtlmvpz_9fc584363087
tags: ["process hierarchy", "watchdog pattern", "MCP (Model Context Protocol)", "parent PID (PPID)", "commandrun"]
timestamp: 2026-07-20T19:09:51.762127+00:00
source: agentmemory
session_id: 20260720_094317_18534f
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic script to map the process tree of agentmemory-mcp instances. This reveals a mix of managed watchdog chains and direct parenting by VS Code extensions, helping identify why some processes might not be correctly supervised.

## Facts
- Multiple agentmemory-mcp instances are alive (PIDs: 6778, 15217, 21746, 40160, 56093, 59230).
- Some instances (15217, 21746, 56093) are direct children of VS Code extension processes (kilo-code) without a watchdog.
- Other instances are managed by watchdog processes (6776, 40159, 59224) targeting specific Hermes CLI/server PIDs.
- The current session file ~/.agentmemory/current-session identifies session ID: ses_1784566438_15235.

## Concepts
- process hierarchy
- watchdog pattern
- MCP (Model Context Protocol)
- parent PID (PPID)

## Files
- `~/.agentmemory/current-session`

_Importance: 5 · Confidence: 1_
