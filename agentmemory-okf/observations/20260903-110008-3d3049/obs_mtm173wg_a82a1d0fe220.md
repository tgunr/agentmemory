---
type: discovery
title: Look up BTT trigger definition via MCP server
description: Queried MCP at http://127.0.0.1:64832/mcp for trigger definition at line 571
resource: agentmemory://observation/obs_mtm173wg_a82a1d0fe220
tags: ["BetterTouchTool", "MCP server", "BTTTriggerConfig", "BTTTriggerType", "OSC trigger", "menu bar icon trigger", "discovery"]
timestamp: 2026-09-03T21:22:44.984967+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

Queried the local BetterTouchTool MCP server to retrieve the trigger definition at line 571 via a run_javascript call. The response documented menu bar icon triggers (674/680/681/803), variable value changed triggers (789), and OSC message received triggers (850), including their BTTTriggerConfig properties and example JSON structures. The command was flagged by a security scan for piping cat output directly to python3 but was auto-approved.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript tool executing ai.lookup_btt_trigger_definition({line_number: 571})
- Raw output saved to /tmp/btt_trig_def.json, then parsed with python3 and truncated to 6000 chars
- Returned trigger types: 674 Menu Bar Icon, 680 Menu Bar Icon (AppleScript), 681 Menu Bar Icon (Shell Script), 803 Hidden Status Item
- Returned trigger types: 789 Variable Value Changed, 850 OSC Message Received
- Security scan flagged HIGH for pipe to interpreter (cat | python3); command was auto-approved
- Exit code 0, no error returned

## Concepts
- BetterTouchTool
- MCP server
- BTTTriggerConfig
- BTTTriggerType
- OSC trigger
- menu bar icon trigger

## Files
- `/tmp/btt_trig_def.json`

_Importance: 5 · Confidence: 1_
