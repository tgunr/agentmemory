---
type: CommandRun
title: MCP BTT documentation search via run_javascript
description: curl POST to local MCP server at port 64832 searching BetterTouchTool docs
resource: agentmemory://observation/obs_mtm1muvt_bc9f1256f49c
tags: ["BetterTouchTool documentation", "MCP (Model Context Protocol)", "AppleScript", "JavaScript for Automation", "shell script trigger configuration", "update_interval", "commandrun"]
timestamp: 2026-09-03T21:34:59.795541+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server on port 64832 using session 8372295C-0BBD-4C82-8381-A49E9DACC0BA. The command invoked run_javascript to search BetterTouchTool documentation for shell script trigger configuration details, returning 5 results about AppleScript and JavaScript automation APIs including update_interval, triggers, and menu bar widget methods.

## Facts
- curl command used Mcp-Session-Id header "8372295C-0BBD-4C82-8381-A49E9DACC0BA" targeting http://127.0.0.1:64832/mcp
- Invoked MCP tool "run_javascript" executing an async function that calls ai.search_bettertouchtool_documentation
- Search query: "menu bar icon shell script content trigger type 681 configuration update interval"
- Returned 5 results covering update_interval, export_preset, import_preset, get_preset_details, get_menu_item_details, reveal_element_in_ui, update_touch_bar_widget, trigger_action, execute_assigned_actions_for_trigger, trigger, get_triggers, update_trigger
- Documentation sources include docs.folivora.ai/docs/scripting/apple-script and docs.folivora.ai/docs/webview/javascript

## Concepts
- BetterTouchTool documentation
- MCP (Model Context Protocol)
- AppleScript
- JavaScript for Automation
- shell script trigger configuration
- update_interval

## Files
- `https://docs.folivora.ai/docs/scripting/apple-script`
- `https://docs.folivora.ai/docs/webview/javascript`
- `https://docs.folivora.ai/docs/scripting`

_Importance: 5 · Confidence: 1_
