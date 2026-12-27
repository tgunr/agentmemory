---
type: CommandRun
title: MCP run_javascript call for BetterTouchTool menuBar failed
description: POST to local MCP server at 127.0.0.1:64832 with session cookie
resource: agentmemory://observation/obs_mtm27nky_089796eed57b
tags: ["MCP protocol", "BetterTouchTool UI automation", "process_identifier", "get_running_apps_for_ui", "commandrun"]
timestamp: 2026-09-03T21:51:10.111076+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Attempted to query BetterTouchTool's menu bar UI structure via an MCP run_javascript call. The call executed but returned an error because the required process_identifier parameter was missing; it must first be retrieved using get_running_apps_for_ui before UI structure queries can succeed.

## Facts
- MCP server endpoint: http://127.0.0.1:64832/mcp
- Called method: tools/call with name run_javascript
- JavaScript invoked ai.get_app_ui_structure({app_name: \"BetterTouchTool\", element_type: \"menuBar\"})
- Response: success=false, error=\"Missing required parameter: process_identifier\"
- Note states process_identifier must be obtained from get_running_apps_for_ui tool
- Session header Mcp-Session-Id was set to 8372295C-0BBD-4C82-8381-A49E9DACC0BA

## Concepts
- MCP protocol
- BetterTouchTool UI automation
- process_identifier
- get_running_apps_for_ui

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
