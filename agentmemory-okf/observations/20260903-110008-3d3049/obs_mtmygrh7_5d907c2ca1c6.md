---
type: CommandRun
title: MCP refresh_menubar_item unavailable via local server
description: curl POST to localhost:64832/mcp returned tool-not-available error
resource: agentmemory://observation/obs_mtmygrh7_5d907c2ca1c6
tags: ["MCP server", "BetterTouchTool", "run_javascript", "menubar item", "tool availability", "commandrun"]
timestamp: 2026-09-04T12:54:02.775079+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server on port 64832 to invoke run_javascript attempting to refresh a menubar item via ai.refresh_menubar_item. The server returned a JSON-RPC error stating that refresh_menubar_item is not available in the current chat configuration, while listing alternative tools such as retrieve_app_menubar_items. This indicates the requested menubar refresh capability is absent from the active tool set.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Called run_javascript with uuid 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 targeting ai.refresh_menubar_item
- Error returned: Tool 'refresh_menubar_item' is not available in this chat configuration
- Available tools include retrieve_app_menubar_items, click_ui_element, run_apple_script, and many others
- HTTP exit code 0, no stderr error

## Concepts
- MCP server
- BetterTouchTool
- run_javascript
- menubar item
- tool availability

_Importance: 4 · Confidence: 1_
