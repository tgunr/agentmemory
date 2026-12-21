---
type: Search
title: Look up BetterTouchTool menu bar shell script trigger JSON
description: MCP run_javascript call returned the BTT trigger JSON reference index
resource: agentmemory://observation/obs_mtlrppvs_d7dcbab10f5d
tags: ["BetterTouchTool trigger JSON", "BTTTriggerType", "MCP JSON-RPC", "run_javascript", "menu bar item shell script", "trigger definitions", "search"]
timestamp: 2026-09-03T16:57:17.117614+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent queried a local MCP server using run_javascript to look up the BetterTouchTool trigger JSON definition for a menu bar item shell script. The response returned the BTT trigger JSON reference index covering required and optional fields, trigger class enums, and a line-indexed section list. The output was truncated mid-index, so detailed trigger definitions were not retrieved.

## Facts
- Queried local MCP server at http://127.0.0.1:64832/mcp via JSON-RPC with Mcp-Session-Id 8372295C-0BBD-4C82-8381-A49E9DACC0BA using run_javascript and ai.lookup_btt_trigger_definition with query 'menu bar item shell script'
- Reference defines a basic trigger requiring BTTTriggerType (number), BTTTriggerClass (string), and BTTActionsToExecute array containing action objects such as BTTPredefinedActionType 45
- Optional fields include BTTUUID, BTTTriggerTypeDescription, BTTEnabled (default 1), BTTEnabled2, BTTOrder, BTTActionsToExecute, and BTTRequiredModifierKeys (Command 1048576, Option 524288, Control 262144, Shift 131072, Fn 8388608, combined with OR)
- Trigger class values include BTTTriggerTypeTouchpadAll, TouchpadBuiltIn, TouchpadMagicTrackpad, TouchpadMagicTrackpad2, MagicMouse, OtherTriggers, KeyboardShortcut, KeySequence, RecognizedDrawing, NormalMouse, SiriRemote, TouchBar, StreamDeck, NotchBar, FloatingMenu, MIDI, GenericDevice, and BTTRemote
- Section index starts Trackpad Gestures at L47, Magic Mouse at L218, Other Triggers/Automations at L297 with subsections Named Trigger L301, Launcher Simple JSON Item L346, Application Lifecycle L372, Window Events L398, System Events L407, Battery L433, WiFi L455, USB Device L475, Bluetooth Device L498, Bluetooth LE Proximity L504, Display & Screen L512, Notch Interactions L520
- Response was truncated after the section index began, so only the reference index portion is available

## Concepts
- BetterTouchTool trigger JSON
- BTTTriggerType
- MCP JSON-RPC
- run_javascript
- menu bar item shell script
- trigger definitions

_Importance: 4 · Confidence: 1_
