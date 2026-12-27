---
type: CommandRun
title: Looked up BTT trigger definition type 681 via MCP
description: curl POST to local MCP server running run_javascript
resource: agentmemory://observation/obs_mtm1l7gi_43203d49c0f6
tags: ["BetterTouchTool trigger definition", "MCP Model Context Protocol server", "run_javascript tool", "commandrun"]
timestamp: 2026-09-03T21:33:42.780791+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

A curl POST to the local MCP server executed a JavaScript function that looked up the BetterTouchTool trigger definition for trigger_type 681. The response returned the BTT Trigger JSON Reference index, documenting trigger structure, required and optional fields, BTTTriggerClass values, and a section index with line numbers for detailed categories. This was an information discovery action about BTT trigger configuration.

## Facts
- Session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- MCP endpoint: http://127.0.0.1:64832/mcp
- Called tools/call -> run_javascript with ai.lookup_btt_trigger_definition({trigger_type: 681})
- Returned BetterTouchTool Trigger JSON Reference index documentation
- Output was truncated at approximately 6000 characters
- Documentation lists required fields: BTTTriggerType, BTTTriggerClass, BTTActionsToExecute
- Section index maps trigger categories to line numbers (e.g., Trackpad Gestures L47, Magic Mouse L218)

## Concepts
- BetterTouchTool trigger definition
- MCP Model Context Protocol server
- run_javascript tool

_Importance: 4 · Confidence: 1_
