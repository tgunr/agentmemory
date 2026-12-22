---
type: CommandRun
title: MCP BTT trigger definition lookup via curl
description: POST to local MCP server querying menu bar icon shell script trigger
resource: agentmemory://observation/obs_mtm1e78y_ed8776ba30c6
tags: ["BetterTouchTool BTT trigger JSON schema", "MCP server Model Context Protocol", "ai.lookup_btt_trigger_definition", "curl HTTP POST", "commandrun"]
timestamp: 2026-09-03T21:28:15.918354+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A curl POST was sent to a local MCP server on port 64832 to look up BetterTouchTool trigger definitions for "menu bar icon shell script". The run_javascript tool returned a truncated JSON reference index describing BTT trigger structure, required fields, optional fields, trigger class values, and a section index with line numbers for detailed definitions.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Endpoint: http://127.0.0.1:64832/mcp with Mcp-Session-Id header
- Method: tools/call on run_javascript executing ai.lookup_btt_trigger_definition
- Query: menu bar icon shell script
- Result: BTT Trigger JSON Reference index (output truncated at ~4000 chars)
- Required trigger fields: BTTTriggerType (number), BTTTriggerClass (string), BTTActionsToExecute (array)
- Trigger classes include: Trackpad, Magic Mouse, Other Triggers, Keyboard Shortcut, Key Sequence, Touch Bar, Stream Deck, MIDI, and others
- Section index maps categories to line numbers for detailed definitions

## Concepts
- BetterTouchTool BTT trigger JSON schema
- MCP server Model Context Protocol
- ai.lookup_btt_trigger_definition
- curl HTTP POST

_Importance: 5 · Confidence: 1_
