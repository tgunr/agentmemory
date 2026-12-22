---
type: CommandRun
title: MCP lookup BTT trigger definition at line 571
description: Terminal curl to local MCP server querying BetterTouchTool trigger docs
resource: agentmemory://observation/obs_mtm1g7uq_6bca841c7938
tags: ["BetterTouchTool", "BTTTriggerConfig", "MCP server", "trigger types", "commandrun"]
timestamp: 2026-09-03T21:29:50.013508+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal command posted an MCP tools/call to the local BetterTouchTool server to look up trigger definition documentation at line 571. The result detailed several BTT trigger types (menu bar icons, AppleScript/shell scripts, variable changes, OSC messages) including their configuration properties, available variables, and example JSON structures, which were written to /tmp/l571.json and printed.

## Facts
- MCP session ID: 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- Called run_javascript with ai.lookup_btt_trigger_definition({line_number: 571})
- Response saved to /tmp/l571.json and parsed via python3
- Retrieved trigger types: 674 Menu Bar Icon, 680 AppleScript, 681 Shell Script, 803 Always Hidden Status Item
- Retrieved trigger types: 789 Variable Value Changed, 850 OSC Message Received
- Configs use BTTTriggerConfig with properties like BTTTouchBarItemSFSymbolDefaultIcon, BTTTouchBarAppleScriptString, BTTTouchBarShellScriptString, BTTAdditionalConfiguration, BTTGestureConfig
- OSC trigger exposes variables BTTOSCAddress, BTTOSCArgsJSON, BTTOSCArgN, BTTOSCSourceHost, BTTOSCReceiveCounter
- Example JSON payloads shown for each trigger type with BTTActionsToExecute

## Concepts
- BetterTouchTool
- BTTTriggerConfig
- MCP server
- trigger types

## Files
- `/tmp/l571.json`

_Importance: 5 · Confidence: 1_
