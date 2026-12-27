---
type: CommandRun
title: Fetched BTT trigger JSON via MCP run_javascript
description: Retrieved trigger list from BetterTouchTool local MCP server
resource: agentmemory://observation/obs_mtm21jow_8a27a88b1dfb
tags: ["BetterTouchTool", "MCP server", "trigger configuration", "JSON-RPC", "commandrun"]
timestamp: 2026-09-03T21:46:25.131138+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl command queried the local BetterTouchTool MCP server for a trigger by UUID. The response returned a large JSON array (86KB) of trigger definitions across multiple apps, truncated at 50K. The data includes trigger metadata, action types, shortcuts, and app scoping.

## Facts
- POSTed to http://127.0.0.1:64832/mcp with Mcp-Session-Id 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called tools/call run_javascript to invoke ai.get_trigger_json with uuid F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Response contained 86139 chars total; only first 50000 shown, 36139 remaining
- Result is an array of BTTTrigger objects from the Default preset
- Triggers span apps: Global, Xcode, Trash, Safari
- Trigger types include Leftclick Green Window Button (615), keyboard shortcuts (0), rightclick (1001), mouse button 3 (1003), key sequences (624)
- First trigger DE192211-... performs Zoom Window Under Cursor with sub-actions Move Mouse To Position and Left Click
- Xcode trigger 14FCB360-... maps F1 (keycode 122) to Trigger Context Menu Item "Lookup In Dash" with Move Mouse sub-action

## Concepts
- BetterTouchTool
- MCP server
- trigger configuration
- JSON-RPC

## Files
- `/tmp/current_trigger.json`

_Importance: 4 · Confidence: 1_
