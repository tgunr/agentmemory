---
type: CommandRun
title: MCP tool call looked up BTT trigger definitions at line 571
description: curl POST to local MCP server invoked run_javascript with ai.lookup_btt_trigger_definition
resource: agentmemory://observation/obs_mtm1lcye_2e0a03a717cf
tags: ["MCP tool call", "BetterTouchTool trigger definition", "BTTTriggerConfig", "OSC message", "menu bar icon", "run_javascript", "commandrun"]
timestamp: 2026-09-03T21:33:49.907136+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A terminal curl command invoked an MCP tool over HTTP to run JavaScript that looked up BetterTouchTool trigger definitions at line 571. The response documented menu bar icon triggers (674, 680, 681, 803), variable change triggers (789), and OSC message triggers (850), including their BTTTriggerConfig properties and example JSON payloads. This provides reference material for configuring BTT triggers programmatically.

## Facts
- MCP POST sent to http://127.0.0.1:64832/mcp with session ID 8372295C-0BBD-4C82-8381-A49E9DACC0BA
- JavaScript executed: ai.lookup_btt_trigger_definition({line_number: 571}) via run_javascript tool, id 42
- Returned documentation for Custom Menu Bar Icons: trigger types 674, 680, 681, 803
- Returned documentation for Variable Value Changed: trigger type 789
- Returned documentation for OSC Message Received: trigger type 850, default listen address 127.0.0.1 port 8000
- BTTTriggerConfig properties include BTTTouchBarButtonColor, BTTTouchBarFontColor, BTTTouchBarButtonFontSize, BTTTouchBarOnlyShowIcon, BTTTouchBarItemSFSymbolDefaultIcon, BTTTouchBarItemIconWidth, BTTTouchBarItemIconHeight, BTTTouchBarScriptUpdateInterval, BTTTouchBarAppleScriptString, BTTTouchBarShellScriptString
- OSC trigger uses BTTGestureConfig as address filter and exposes variables like BTTOSCAddress, BTTOSCArgsJSON, BTTOSCArg0

## Concepts
- MCP tool call
- BetterTouchTool trigger definition
- BTTTriggerConfig
- OSC message
- menu bar icon
- run_javascript

_Importance: 5 · Confidence: 1_
