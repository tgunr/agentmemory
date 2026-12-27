---
type: CommandRun
title: MCP run_javascript call fails: missing required parameter query
description: POST to http://127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzdt7i_2343478dea23
tags: ["MCP protocol", "JavaScript execution via MCP", "UI automation / accessibility API", "Missing required parameter error", "commandrun"]
timestamp: 2026-09-04T13:19:44.668343+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST to the local MCP server executed a JavaScript function via the run_javascript tool. The function attempted to find UI elements with role AXMenuBarItem for process 10865, but the underlying ai.find_ui_elements call failed because the required query parameter was not supplied. The command itself succeeded (exit code 0), but the returned JS result contained an error.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called tool: tools/call with name run_javascript
- JS invoked ai.find_ui_elements({role:"AXMenuBarItem", process_identifier:10865})
- Returned error: Missing required parameter: query
- HTTP exit code: 0; JSON-RPC id: 244

## Concepts
- MCP protocol
- JavaScript execution via MCP
- UI automation / accessibility API
- Missing required parameter error

_Importance: 5 · Confidence: 1_
