---
type: CommandRun
title: Retrieved BetterTouchTool menubar items via MCP
description: POST to local MCP server at 127.0.0.1:64832/mcp
resource: agentmemory://observation/obs_mtm1991a_2caa1e026eb3
tags: ["MCP (Model Context Protocol)", "run_javascript tool", "ai.retrieve_app_menubar_items", "BetterTouchTool menubar automation", "JSON-RPC 2.0", "commandrun"]
timestamp: 2026-09-03T21:24:24.953640+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent queried a local MCP server to inspect BetterTouchTool's menubar state via JavaScript execution. The response indicates BetterTouchTool's menubar is currently disabled and has no child items, which may matter for UI automation or app control workflows.

## Facts
- Sent JSON-RPC 2.0 request with id 26 to http://127.0.0.1:64832/mcp
- Used MCP session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript tool executing ai.retrieve_app_menubar_items({app_name: "BetterTouchTool"})
- Result: enabled=false, title="Menubar Root for App:BetterTouchTool", children=[]
- HTTP exit code 0, no error returned

## Concepts
- MCP (Model Context Protocol)
- run_javascript tool
- ai.retrieve_app_menubar_items
- BetterTouchTool menubar automation
- JSON-RPC 2.0

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 4 · Confidence: 1_
