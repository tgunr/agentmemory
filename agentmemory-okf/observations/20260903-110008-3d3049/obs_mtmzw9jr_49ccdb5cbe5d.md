---
type: CommandRun
title: Queried BetterTouchTool trigger JSON for menubar item UUID
description: Retrieved full trigger config via MCP run_javascript
resource: agentmemory://observation/obs_mtmzw9jr_49ccdb5cbe5d
tags: ["BetterTouchTool trigger", "MCP tool call", "menubar item trigger", "commandrun"]
timestamp: 2026-09-04T13:34:05.651064+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl request to the local MCP server executed a JavaScript function calling ai.get_trigger_json for trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5. The result revealed a BetterTouchTool menubar item trigger whose configured action opens https://app.kilo.ai/credits, with a shell script echoing HELLO123 refreshing every 5 seconds.

## Facts
- Trigger UUID: 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5
- Trigger type: 681 (Menubar Item), belongs to "Default" preset, Global app
- Action UUID: 69B137EE-38D3-4FB8-B8D9-E4001DF8EE4A, predefined action type 59 "Open URL or Open URL With Selection"
- Action opens URL: https://app.kilo.ai/credits
- Trigger config shell script: "echo HELLO123" with 5-second update interval
- TouchBar button font size: 12, only show icon disabled

## Concepts
- BetterTouchTool trigger
- MCP tool call
- menubar item trigger

_Importance: 4 · Confidence: 1_
