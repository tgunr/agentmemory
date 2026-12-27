---
type: CommandRun
title: MCP run_javascript failed to access UI for PID 54329
description: Called run_javascript via MCP endpoint localhost:64832 to query menuBar accessibility tree
resource: agentmemory://observation/obs_mtm2809g_ec60f5dfe182
tags: ["MCP protocol", "accessibility API", "UI automation", "JavaScript execution", "commandrun"]
timestamp: 2026-09-03T21:51:26.543321+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST was sent to the local MCP server to execute JavaScript querying the accessibility UI structure (menuBar) for process 54329. The JS function ran successfully but returned an error indicating the app's UI cannot be accessed—likely because the app is not running, lacks windows, or does not support accessibility. No system state was changed; this was a diagnostic probe.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Method: tools/call, tool: run_javascript
- Target process: PID 54329, element_type: menuBar
- Result: error "Cannot access UI for PID 54329", success: false
- Exit code: 0, no shell-level error

## Concepts
- MCP protocol
- accessibility API
- UI automation
- JavaScript execution

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
