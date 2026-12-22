---
type: CommandRun
title: BetterTouchTool search for menu bar icon widget JSON scripting
description: Local MCP run_javascript search returned BetterTouchTool floating menu and script widget docs
resource: agentmemory://observation/obs_mtm1a6b5_2d8090fc6da7
tags: ["BetterTouchTool", "floating menus", "JavaScript scripting", "Simple JSON Format", "script widgets", "MCP JSON-RPC", "BTTTriggerConfig", "commandrun"]
timestamp: 2026-09-03T21:25:08.077258+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal command queried the local MCP server through JSON-RPC tools/call run_javascript to search BetterTouchTool documentation for a menu bar icon widget script that returns JSON title and text. The search returned five results, with the top hits explaining floating-menu Script tabs and Stream Deck Script Widgets that can return JSON or HTML for text and appearance updates; output was truncated after the third result.

## Facts
- A terminal command POSTed JSON-RPC id 29 to http://127.0.0.1:64832/mcp and called the run_javascript MCP tool, which invoked ai.search_bettertouchtool_documentation with the query "menu bar icon widget script must return JSON title text example".
- The search reported 5 results. The top result at https://docs.folivora.ai/docs/floating-menus/scripting had relevance 0.56 and stated that BetterTouchTool 4.764+ can use Simple JSON Format with JavaScript to dynamically retrieve floating menu contents.
- The floating menus scripting doc says each floating menu item has a Script tab that can return text or a JSON string describing attributes to update content and appearance; scripts can use AppleScript or JavaScript, and update_menu_item can update menu items from other scripts.
- Result 2 at https://docs.folivora.ai/docs/stream-deck/script-widgets had relevance 0.54 and explained that Script Widget output can override configured appearance text; an optional checkbox is labeled "Do not update title based on script output - just use for regex matching and loading the configured appearance."
- The Stream Deck Script Widget doc also says it can return basic HTML or escaped JSON defining new text and appearance properties; supported properties can be discovered by configuring a button and inspecting the BTTTriggerConfig section in its JSON.
- Result 3 at https://docs.folivora.ai/docs/floating-menus/json-ai-creation had relevance 0.50 and covered JSON/AI floating menu creation, including menu widget properties such as BTTMenuWidgetNowPlayingShowProgress and BTTMenuWidgetNowPlayingAllowedApps.
- The tool output was truncated after the third result.

## Concepts
- BetterTouchTool
- floating menus
- JavaScript scripting
- Simple JSON Format
- script widgets
- MCP JSON-RPC
- BTTTriggerConfig

_Importance: 4 · Confidence: 1_
