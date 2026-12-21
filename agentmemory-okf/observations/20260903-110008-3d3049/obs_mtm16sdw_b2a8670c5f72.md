---
type: CommandRun
title: Searched BetterTouchTool documentation via local MCP server
description: curl POST to http://127.0.0.1:64832/mcp using run_javascript tool
resource: agentmemory://observation/obs_mtm16sdw_b2a8670c5f72
tags: ["BetterTouchTool floating menu scripting", "update_menu_item function", "JSON5 menu item properties", "MCP server local API", "BetterTouchTool ドキュメント検索", "commandrun"]
timestamp: 2026-09-03T21:22:30.059411+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl command was sent to a local MCP server on port 64832 to search BetterTouchTool documentation for menu bar item shell script update interval and live text. The search returned 5 results focused on floating menu scripting, describing how to update menu item content and appearance either by returning JSON5 from a script or via the update_menu_item function. The output was truncated to the first 3000 characters of the result.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Tool called: run_javascript invoking ai.search_bettertouchtool_documentation
- Search query: menu bar item shell script update interval live text
- Result count: 5 results found
- Documentation URL referenced: https://docs.folivora.ai/docs/floating-menus/scripting
- Key mechanism: update_menu_item function updates floating menu items by item_uuid or menu_name/item_name
- Alternative method: return JSON5 compliant structure directly from item script to update BTTMenuItemText and other properties
- BTTMenuItemText updates apply configured font and font styles to new text
- Exit code: 0, no error

## Concepts
- BetterTouchTool floating menu scripting
- update_menu_item function
- JSON5 menu item properties
- MCP server local API
- BetterTouchTool ドキュメント検索

## Files
- `https://docs.folivora.ai/docs/floating-menus/scripting`

_Importance: 4 · Confidence: 1_
