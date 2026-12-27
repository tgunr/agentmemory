---
type: CommandRun
title: Searched BTT docs for menu bar script output via MCP
description: curl POST to local MCP server running run_javascript with documentation search
resource: agentmemory://observation/obs_mtmztwzo_8214c27d25ed
tags: ["BetterTouchTool documentation search", "BTT Script Widget JSON output", "BTTTriggerConfig", "commandrun"]
timestamp: 2026-09-04T13:32:16.064137+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command used curl to POST a JSON-RPC request to the local MCP server on port 64832, invoking run_javascript to search BetterTouchTool documentation for how shell script output appears in menu bar items. The search returned 5 relevant results covering floating menu scripting, script examples, and Stream Deck script widgets, revealing that Script Widgets can return JSON to override displayed text and appearance properties.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Search query: "shell script output text not shown menu bar item"
- Found 5 documentation results including Menu Scripting, Script Examples, and Stream Deck Script Widgets
- Script Widgets can return escaped JSON defining new text and appearance properties via the BTTTriggerConfig section
- Result URLs include docs.folivora.ai/docs/floating-menus/scripting, docs.folivora.ai/docs/json/script-examples, docs.folivora.ai/docs/stream-deck/script-widgets

## Concepts
- BetterTouchTool documentation search
- BTT Script Widget JSON output
- BTTTriggerConfig

_Importance: 5 · Confidence: 1_
