---
type: CommandRun
title: MCP run_javascript call fails: update_touch_bar_widget unavailable
description: Local MCP server at 127.0.0.1:64832; session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtm29p6q_5579a9ff38b4
tags: ["MCP (Model Context Protocol)", "BetterTouchTool", "run_javascript", "ai.update_touch_bar_widget", "commandrun"]
timestamp: 2026-09-03T21:52:45.501125+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl command invoked the local MCP server's run_javascript tool to update a BetterTouchTool Touch Bar widget, but ai.update_touch_bar_widget is not available in the current chat configuration. The error response lists the server's available tools, revealing the capability gap for direct touch bar widget control.

## Facts
- curl POST to http://127.0.0.1:64832/mcp with Mcp-Session-Id header and JSON-RPC id 102
- Invoked tools/call with run_javascript tool
- JS function attempted ai.update_touch_bar_widget({uuid:"8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5", text:"TESTVAL123"})
- Error: Tool 'update_touch_bar_widget' is not available in this chat configuration
- Response enumerates available tools including retrieve_touch_bar_plugin_reference, create_floating_menu_from_template, run_javascript, file_read, write_file, run_apple_script, etc.
- curl exit_code: 0; JSON-RPC isError: false but result text contained the tool error

## Concepts
- MCP (Model Context Protocol)
- BetterTouchTool
- run_javascript
- ai.update_touch_bar_widget

_Importance: 5 · Confidence: 1_
