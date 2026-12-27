---
type: CommandRun
title: MCP UI structure query fails for PID 10865
description: curl POST to local MCP server invoking run_javascript
resource: agentmemory://observation/obs_mtmzewrz_0199f6624956
tags: ["MCP protocol", "accessibility API", "UI automation", "JavaScript execution via MCP", "commandrun"]
timestamp: 2026-09-04T13:20:35.946028+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl request to the local MCP server executed a JavaScript function calling ai.get_app_ui_structure for process 10865. The call returned failure because the UI for that PID could not be accessed, likely due to missing accessibility support or the app not running. No shell error occurred; the error was returned as a JSON-RPC result.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, JSON-RPC method tools/call, tool run_javascript
- Target process: PID 10865 with max_depth: 4 via ai.get_app_ui_structure
- Result: success=false, error="Cannot access UI for PID 10865", notes suggest app may not support accessibility or may not be running
- HTTP exit code 0; JSON-RPC isError:false, error surfaced in result text

## Concepts
- MCP protocol
- accessibility API
- UI automation
- JavaScript execution via MCP

_Importance: 3 · Confidence: 1_
