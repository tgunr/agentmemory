---
type: CommandRun
title: Searched BTT docs via local MCP server for menu bar icon script issue
description: curl POST to http://127.0.0.1:64832/mcp using run_javascript tool
resource: agentmemory://observation/obs_mtm1gws2_a182bd29f95c
tags: ["BetterTouchTool documentation", "menu bar icon script output", "MCP server", "Stream Deck script widgets", "statusbar items", "commandrun"]
timestamp: 2026-09-03T21:30:22.316656+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command queried a local Model Context Protocol server on port 64832 using the run_javascript tool to search BetterTouchTool documentation. The search for custom menu bar icon script output not updating the title returned 5 results, revealing that Stream Deck Script Widgets offer a checkbox to prevent script output from changing the configured title, and Custom Menubar Status Items documentation was also retrieved.

## Facts
- Executed curl POST to local MCP server at http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Called tools/call method id 36 with name run_javascript
- JavaScript searched BetterTouchTool documentation for query: custom menu bar icon script output text not showing title stays same
- Search returned 5 results including Menu Scripting (floating-menus/scripting), Stream Deck Script Widgets, and Custom Menubar Status Items (other-triggers/statusbar-items)
- Result 2 documents a checkbox: Do not update title based on script output - just use for regex matching and loading the configured appearance

## Concepts
- BetterTouchTool documentation
- menu bar icon script output
- MCP server
- Stream Deck script widgets
- statusbar items

_Importance: 4 · Confidence: 1_
