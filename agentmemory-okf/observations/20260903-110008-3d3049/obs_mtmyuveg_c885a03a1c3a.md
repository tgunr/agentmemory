---
type: CommandRun
title: Queried BetterTouchTool menubar items via MCP run_javascript
description: POST to http://127.0.0.1:64832/mcp with MCP session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmyuveg_c885a03a1c3a
tags: ["MCP protocol", "run_javascript", "BetterTouchTool", "macOS menubar automation", "commandrun"]
timestamp: 2026-09-04T13:05:01.044882+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 2
confidence: 1
---
# Summary

A terminal curl request was sent to a local MCP server on port 64832, executing a JavaScript function to retrieve menubar items for BetterTouchTool. The result indicates BetterTouchTool's menubar is disabled and has no child items, suggesting the app is not currently exposing a menubar.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call method with tool name run_javascript
- JavaScript invoked ai.retrieve_app_menubar_items({app_name: "BetterTouchTool"})
- Result: enabled=false, title="Menubar Root for App:BetterTouchTool", children=[]
- Exit code: 0, no error returned

## Concepts
- MCP protocol
- run_javascript
- BetterTouchTool
- macOS menubar automation

_Importance: 2 · Confidence: 1_
