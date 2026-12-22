---
type: CommandRun
title: Extracted BTT trigger type definitions from JSON
description: Ran cat | python3 to print first 6000 chars of /tmp/btt_trig_def.json
resource: agentmemory://observation/obs_mtm1di0e_ab8c74a15f94
tags: ["BetterTouchTool triggers", "BTTTriggerConfig", "BTTTriggerType", "menu bar icons", "OSC messages", "commandrun"]
timestamp: 2026-09-03T21:27:43.209179+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Extracted and displayed the first 6000 characters of a JSON result file containing BetterTouchTool trigger type definitions. The output covers menu bar icon triggers (types 674/680/681/803) with their BTTTriggerConfig properties, variable change triggers (789), and OSC message triggers (850) with available variables. The command triggered a HIGH security flag for piping cat output directly to python3 but was auto-approved.

## Facts
- Command: cat /tmp/btt_trig_def.json | python3 -c "import json,sys; d=json.load(sys.stdin); text = d['result']['content'][0]['text']; print(text[:6000])"
- Exit code 0, no error; command was flagged HIGH by security scan (pipe to interpreter) and auto-approved
- Output documents BTT trigger types: Custom Menu Bar Icons (674, 680, 681, 803), Variable Value Changed (789), OSC Message Received (850)
- Menu bar icon config uses BTTTriggerConfig with properties like BTTTouchBarItemSFSymbolDefaultIcon, BTTTouchBarAppleScriptString, BTTTouchBarShellScriptString
- OSC trigger (850) listens on configurable host/port (default 127.0.0.1:8000) and exposes variables like BTTOSCAddress, BTTOSCArgsJSON, BTTOSCArgN

## Concepts
- BetterTouchTool triggers
- BTTTriggerConfig
- BTTTriggerType
- menu bar icons
- OSC messages

## Files
- `/tmp/btt_trig_def.json`

_Importance: 4 · Confidence: 1_
