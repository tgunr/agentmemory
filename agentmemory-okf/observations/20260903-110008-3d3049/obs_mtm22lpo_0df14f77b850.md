---
type: CommandRun
title: MCP remove_trigger tool unavailable via run_javascript
description: curl POST to local MCP server attempting to delete trigger F79EF3C3-39DC-46A1-96A0-3E9161DAD278
resource: agentmemory://observation/obs_mtm22lpo_0df14f77b850
tags: ["MCP protocol", "remove_trigger", "BetterTouchTool trigger management", "run_javascript", "commandrun"]
timestamp: 2026-09-03T21:47:14.407233+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to the local MCP server on port 64832 using session 8372295C-0BBD-4C82-8381-A49E9DACC0BA to run JavaScript that calls ai.remove_trigger for trigger UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278. The MCP server responded that remove_trigger is not available in this chat configuration and listed the available tools instead. The shell command itself exited successfully (exit_code 0).

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- Tool called: run_javascript invoking ai.remove_trigger({uuid: "F79EF3C3-39DC-46A1-96A0-3E9161DAD278"})
- Error returned: Tool 'remove_trigger' is not available in this chat configuration
- Command exit code: 0, no shell error

## Concepts
- MCP protocol
- remove_trigger
- BetterTouchTool trigger management
- run_javascript

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
