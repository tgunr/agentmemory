---
type: CommandRun
title: Queried BTT trigger definition via MCP run_javascript
description: POST to http://127.0.0.1:64832/mcp with session 8372295C-0BBD-4C82-8381-A49E9DACC0BA
resource: agentmemory://observation/obs_mtmzujlc_5f410fc29344
tags: ["BetterTouchTool", "BTTTriggerConfig", "BTT trigger types", "MCP protocol", "run_javascript", "commandrun"]
timestamp: 2026-09-04T13:32:45.354890+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command was executed against a local MCP server to look up BetterTouchTool trigger definition for trigger type 681. The returned documentation covers menu bar icon triggers (674, 680, 681), hidden status items (803), variable change triggers (789), and OSC message triggers (850), including their configuration properties and JSON schemas. This matters for understanding how to configure BTT triggers programmatically, especially shell-script-based menu bar icons.

## Facts
- curl POST to MCP endpoint http://127.0.0.1:64832/mcp using Mcp-Session-Id header
- Called tools/call method id 287 with run_javascript, executing async function that calls ai.lookup_btt_trigger_definition({trigger_type:681, line_number:571})
- Result documents BetterTouchTool trigger types: 674/680/681 Menu Bar Icons, 803 Always Hidden Status Item, 789 Variable Value Changed, 850 OSC Message Received
- Trigger type 681 is "Menu Bar Icon (Shell Script content)" configured via BTTTriggerConfig with BTTTouchBarShellScriptString
- OSC trigger (850) exposes variables BTTOSCAddress, BTTOSCArgsJSON, BTTOSCArgN, BTTOSCSourceHost, BTTOSCReceiveCounter, etc.
- JSON config examples provided for BTTTriggerType, BTTTriggerClass, BTTTriggerConfig, and BTTActionsToExecute fields

## Concepts
- BetterTouchTool
- BTTTriggerConfig
- BTT trigger types
- MCP protocol
- run_javascript

## Files
- `http://127.0.0.1:64832/mcp`

_Importance: 5 · Confidence: 1_
