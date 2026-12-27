---
type: CommandRun
title: Queried BetterTouchTool docs via MCP for shell script menu bar output
description: curl POST to localhost:64832/mcp calling run_javascript with ai.search_bettertouchtool_documentation
resource: agentmemory://observation/obs_mtm1m73i_5570d4cc85fe
tags: ["BetterTouchTool documentation search", "MCP protocol", "run_javascript", "shell script menu bar", "commandrun"]
timestamp: 2026-09-03T21:34:28.969555+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server to run JavaScript that searched BetterTouchTool documentation. The query returned 5 results about menu scripting, script examples, and Stream Deck widgets, including details on updating floating menu items via JavaScript or AppleScript and returning JSON for appearance updates.

## Facts
- Executed curl command with Mcp-Session-Id header to MCP server at 127.0.0.1:64832
- Called tools/call method with id 45, invoking run_javascript tool
- JavaScript searched BTT documentation for "shell script menu bar output display text" using ai.search_bettertouchtool_documentation
- Found 5 results including Menu Scripting (folivora.ai/docs/floating-menus/scripting), Script Examples, and Stream Deck Script Widgets
- Result content describes dynamically retrieving floating menu contents via Simple JSON Format and updating menu items via scripts

## Concepts
- BetterTouchTool documentation search
- MCP protocol
- run_javascript
- shell script menu bar

_Importance: 3 · Confidence: 1_
