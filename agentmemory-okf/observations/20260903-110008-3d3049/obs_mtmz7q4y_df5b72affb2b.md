---
type: CommandRun
title: MCP run_javascript executes left click at (1690, 8)
description: Terminal curl POST to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmz7q4y_df5b72affb2b
tags: ["MCP protocol", "JSON-RPC", "run_javascript", "desktop automation click", "commandrun"]
timestamp: 2026-09-04T13:15:00.749892+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal curl command sent a JSON-RPC 2.0 request to a locally running MCP server, invoking the run_javascript tool to execute a click at screen coordinates (1690, 8). The server confirmed successful execution with no error, returning the click confirmation message.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp
- JSON-RPC method: tools/call with tool name run_javascript, id 224
- JavaScript executed: ai.click({x:1690, y:8})
- Result: Performed left click at (1690,8), isError: false

## Concepts
- MCP protocol
- JSON-RPC
- run_javascript
- desktop automation click

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 3 · Confidence: 1_
