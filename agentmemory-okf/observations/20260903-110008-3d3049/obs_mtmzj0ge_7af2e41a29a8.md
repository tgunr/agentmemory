---
type: CommandRun
title: Retrieved BetterTouchTool menubar items via MCP
description: POST tools/call to local MCP server on port 64832
resource: agentmemory://observation/obs_mtmzj0ge_7af2e41a29a8
tags: ["MCP protocol", "JSON-RPC 2.0", "BetterTouchTool", "menubar retrieval", "commandrun"]
timestamp: 2026-09-04T13:23:47.337729+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server using JSON-RPC 2.0 to call the retrieve_app_menubar_items tool for BetterTouchTool. The server returned that the app's menubar root exists but is disabled and contains no child items, meaning BetterTouchTool currently has no menubar items exposed.

## Facts
- MCP tool: retrieve_app_menubar_items
- Target app: BetterTouchTool
- Server endpoint: http://127.0.0.1:64832/mcp
- Response: enabled=false, title="Menubar Root for App:BetterTouchTool", children empty
- Exit code: 0, no error

## Concepts
- MCP protocol
- JSON-RPC 2.0
- BetterTouchTool
- menubar retrieval

_Importance: 3 · Confidence: 1_
