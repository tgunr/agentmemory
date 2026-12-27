---
type: CommandRun
title: Desktop-commander MCP output read shows repeated server restarts
description: Reading PID 94817 output via mcp__desktop_commander__read_process_output
resource: agentmemory://observation/obs_mt7hcict_5c0bc66c0798
tags: ["MCP server instability", "desktop-commander", "process output reading", "commandrun"]
timestamp: 2026-08-24T16:58:18.217700+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

Reading process output from PID 94817 revealed that the desktop-commander MCP server restarted at least 16 times on 2026-08-24 between 10:19 and 11:54, suggesting server instability. The Python environment uses pyenv 3.13.2 with httpx2 2.7.0 and starlette 1.3.1. An unsupported "action" parameter was included in the call but ignored.

## Facts
- An unsupported parameter "action" was passed to read_process_output and ignored; supported parameters are pid, timeout_ms, offset, length, verbose_timing
- Process output shows fresh pyenv 3.13.2 import check with mcp, httpx2 2.7.0, starlette 1.3.1
- Desktop-commander logs at /Users/davec/.hermes/logs/mcp-stderr.log record 16 server start events between 10:19:53 and 11:54:22 on 2026-08-24
- Repeated "starting MCP server 'desktop-commander'" entries indicate instability or frequent restarts

## Concepts
- MCP server instability
- desktop-commander
- process output reading

## Files
- `/Users/davec/.hermes/logs/mcp-stderr.log`

_Importance: 5 · Confidence: 1_
