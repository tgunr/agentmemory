---
type: CommandRun
title: MCP run_javascript returned missing query parameter error
description: POST to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmzdyqg_921b0786839d
tags: ["MCP protocol", "tools/call", "run_javascript", "AXMenuBarItem", "UI automation", "accessibility API", "commandrun"]
timestamp: 2026-09-04T13:19:51.826695+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server to execute JavaScript through the run_javascript tool. The script attempted to find UI elements with role AXMenuBarItem in process 10865, but the underlying ai.find_ui_elements call failed with "Missing required parameter: query" despite query being supplied, returning success:false.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp, method tools/call, id 245
- JavaScript called ai.find_ui_elements with process_identifier 10865 and query role AXMenuBarItem
- Response isError false but content reports error "Missing required parameter: query", success false
- curl exit code 0

## Concepts
- MCP protocol
- tools/call
- run_javascript
- AXMenuBarItem
- UI automation
- accessibility API

_Importance: 4 · Confidence: 1_
