---
type: CommandRun
title: Updated BTT trigger touch bar button name via MCP JavaScript
description: POST to local MCP endpoint 127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzmmhv_7036e12bd077
tags: ["BetterTouchTool", "MCP (Model Context Protocol)", "JSON-RPC 2.0", "run_javascript", "BTTTouchBarButtonName", "ai.update_btt_trigger", "commandrun"]
timestamp: 2026-09-04T13:26:35.871748+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command invoked a JavaScript function through a local MCP server to update a BetterTouchTool trigger. The trigger with UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 had its BTTTouchBarButtonName cleared, and the operation completed successfully as confirmed by the JSON-RPC response.

## Facts
- HTTP POST sent to http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- JSON-RPC 2.0 method tools/call, id 280, tool name run_javascript
- Executed async JS function calling ai.update_btt_trigger with UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Update set BTTTouchBarButtonName to empty string
- Response: updatedTrigger = 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5, isError false
- Command exit code 0, no error

## Concepts
- BetterTouchTool
- MCP (Model Context Protocol)
- JSON-RPC 2.0
- run_javascript
- BTTTouchBarButtonName
- ai.update_btt_trigger

_Importance: 5 · Confidence: 1_
