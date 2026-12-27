---
type: CommandRun
title: Searched BetterTouchTool docs for shell script output in menubar item text
description: MCP run_javascript via curl to local server 127.0.0.1:64832
resource: agentmemory://observation/obs_mtmzbi5z_c849a539522c
tags: ["BetterTouchTool Script Widget", "shell script output menubar item text", "MCP run_javascript documentation search", "commandrun"]
timestamp: 2026-09-04T13:17:57.042050+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command invoked the local MCP server's run_javascript tool to search BetterTouchTool documentation. The search found that script widget output replaces the configured menubar item text unless a specific checkbox is disabled, and that widgets can return HTML or JSON to control appearance. This matters for configuring BTT script widgets that display dynamic shell script output in the menu bar.

## Facts
- Command used curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id header and run_javascript method
- JavaScript called ai.search_bettertouchtool_documentation with query "shell script output display in menubar item text stdout must return"
- Search returned 5 results about BetterTouchTool Script Widgets
- Key result: script output overrides configured appearance text; checkbox "Do not update title based on script output - just use for regex matching and loading the configured appearance" prevents title updates
- Documentation URLs include docs.folivora.ai/docs/stream-deck/script-widgets, /docs/json/script-examples, /docs/floating-menus/scripting
- Script Widgets can return plain text, basic HTML, or escaped JSON to define new text and appearance properties

## Concepts
- BetterTouchTool Script Widget
- shell script output menubar item text
- MCP run_javascript documentation search

_Importance: 4 · Confidence: 1_
