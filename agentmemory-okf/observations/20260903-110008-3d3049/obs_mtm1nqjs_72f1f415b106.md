---
type: CommandRun
title: Failed MCP call to update BetterTouchTool touch bar widget
description: Shell command read kilo usage status and attempted widget update via run_javascript
resource: agentmemory://observation/obs_mtm1nqjs_72f1f415b106
tags: ["MCP protocol", "BetterTouchTool", "touch bar widget", "shell command", "commandrun"]
timestamp: 2026-09-03T21:35:40.835000+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A shell command read the kilo usage status file and attempted to update a BetterTouchTool touch bar widget via an MCP run_javascript call. The target tool update_touch_bar_widget is not available in the current chat configuration, so the widget update failed even though the command exited successfully.

## Facts
- Read ~/.hermes/scripts/kilo_usage_status.txt containing: kilo-auto/frontier · $38.31 left · Pass $31.99/$68.60
- Sent MCP POST to http://127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript to invoke update_touch_bar_widget with uuid F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Error returned: Tool 'update_touch_bar_widget' is not available in this chat configuration
- Command exit code was 0 despite the tool error

## Concepts
- MCP protocol
- BetterTouchTool
- touch bar widget
- shell command

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
