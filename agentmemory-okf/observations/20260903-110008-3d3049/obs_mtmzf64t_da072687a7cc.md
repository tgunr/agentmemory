---
type: CommandRun
title: Attempted get_trigger via run_javascript; tool unavailable
description: MCP session 8372295C-0BBD-4C82-8381-A49E9DACC0BA on port 64832
resource: agentmemory://observation/obs_mtmzf64t_da072687a7cc
tags: ["BetterTouchTool trigger", "MCP tool availability", "run_javascript", "get_trigger", "commandrun"]
timestamp: 2026-09-04T13:20:48.073397+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The user tried to dump a specific BetterTouchTool trigger by invoking ai.get_trigger() inside a run_javascript call through the local MCP server. The call failed because get_trigger is not exposed in the current tool set, though several adjacent BTT trigger tools are available.

## Facts
- User attempted to call ai.get_trigger() for BTT trigger UUID 8D84F1AD-D8A5-4EF8-88B6-6A5F968245E5 via run_javascript
- Error returned: Tool 'get_trigger' is not available in this chat configuration
- Available BTT-related tools include get_selected_btt_trigger, get_trigger_json, lookup_btt_trigger_definition, update_btt_trigger, create_new_btt_trigger_from_json
- Command comment indicates prior attempt with get_string_variable was wrong, considering shared_variables export
- Endpoint: http://127.0.0.1:64832/mcp, session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA

## Concepts
- BetterTouchTool trigger
- MCP tool availability
- run_javascript
- get_trigger

_Importance: 5 · Confidence: 1_
