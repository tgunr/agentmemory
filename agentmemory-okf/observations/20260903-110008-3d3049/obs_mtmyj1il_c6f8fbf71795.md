---
type: CommandRun
title: Queried BTT trigger definition index via MCP run_javascript
description: POST to local MCP server at 127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmyj1il_c6f8fbf71795
tags: ["BetterTouchTool triggers", "BTTTriggerType", "MCP server", "run_javascript", "commandrun"]
timestamp: 2026-09-04T12:55:49.098610+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Executed JavaScript through a local MCP server to look up BetterTouchTool trigger definition for triggerType 681. The result was a large reference document indexing BTT trigger types, classes, required/optional fields, and section line numbers, useful for understanding trigger JSON structure.

## Facts
- MCP endpoint: http://127.0.0.1:64832/mcp with header Mcp-Session-Id: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called ai.lookup_btt_trigger_definition with triggerType 681 via run_javascript tool
- Response id 208 returned a truncated BetterTouchTool Trigger JSON Reference index (~4000 chars)
- Index documents required fields: BTTTriggerType (number), BTTTriggerClass (string), BTTActionsToExecute (array)
- Lists BTTTriggerClass values including Touchpad, Magic Mouse, Keyboard Shortcut, Touch Bar, Stream Deck, MIDI, etc.
- Section index maps trigger categories to line numbers (e.g., Trackpad Gestures L47, Magic Mouse L218, Other Triggers L297)
- Common optional fields documented: BTTUUID, BTTTriggerTypeDescription, BTTEnabled, BTTOrder, BTTRequiredModifierKeys

## Concepts
- BetterTouchTool triggers
- BTTTriggerType
- MCP server
- run_javascript

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
