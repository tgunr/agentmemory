---
type: CommandRun
title: MCP run_javascript UI query fails for PID 41603
description: curl POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtmzlc4y_691b5c67a5ec
tags: ["MCP protocol", "UI automation", "find_ui_elements", "JavaScript execution via MCP", "commandrun"]
timestamp: 2026-09-04T13:25:35.788547+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl POST to the local MCP server executed a JavaScript function via the run_javascript tool to find UI elements matching "TESTVISIBLE" in process 41603. The MCP call succeeded at the transport level, but the underlying UI automation returned an error indicating the application for PID 41603 is not running or not accessible.

## Facts
- Endpoint: http://127.0.0.1:64832/mcp using MCP-Session-Id header
- MCP method: tools/call, tool name: run_javascript
- JavaScript called ai.find_ui_elements({query: "TESTVISIBLE", process_identifier: 41603})
- Result: success false, error "Cannot access UI for PID 41603", notes "Application may not be running or accessible"
- curl exit code 0, no transport-level error

## Concepts
- MCP protocol
- UI automation
- find_ui_elements
- JavaScript execution via MCP

_Importance: 3 · Confidence: 1_
