---
type: CommandRun
title: UI element search via MCP returned access error for PID 10865
description: curl POST to local MCP server running run_javascript to find UI elements
resource: agentmemory://observation/obs_mtmzkwdd_85aae126e97a
tags: ["MCP tools/call", "run_javascript", "UI automation accessibility", "ai.find_ui_elements", "commandrun"]
timestamp: 2026-09-04T13:25:15.358046+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl request to the local MCP server executed a JavaScript function that attempted to find UI elements matching "TESTVISIBLE" in process 10865. The MCP call succeeded but the underlying UI automation reported it cannot access the UI for that PID, likely because the application is not running or not accessible.

## Facts
- Command sent tools/call with method run_javascript to http://127.0.0.1:64832/mcp
- JavaScript called ai.find_ui_elements({query:"TESTVISIBLE", process_identifier:10865})
- JSON-RPC response id 274, isError:false at transport level
- JS function result: success:false, error:"Cannot access UI for PID 10865", notes:"Application may not be running or accessible"
- curl exit code 0, no shell error

## Concepts
- MCP tools/call
- run_javascript
- UI automation accessibility
- ai.find_ui_elements

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
