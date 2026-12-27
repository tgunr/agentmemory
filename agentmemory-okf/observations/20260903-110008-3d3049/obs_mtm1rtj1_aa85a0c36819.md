---
type: discovery
title: BTT trigger "Kilo Usage Meter" configuration inspected
description: Menubar item trigger that displays kilo usage status from a shell script
resource: agentmemory://observation/obs_mtm1rtj1_aa85a0c36819
tags: ["BetterTouchTool trigger", "menubar item", "TouchBar shell script", "Kilo usage meter", "discovery"]
timestamp: 2026-09-03T21:38:51.319959+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Queried the BetterTouchTool trigger by UUID via MCP run_javascript and retrieved its full JSON. The trigger is a menubar item that polls a local status file every 30 seconds and opens the Kilo credits page when clicked. Useful reference for understanding how the Kilo usage meter is wired into BTT.

## Facts
- Trigger UUID: F79EF3C3-39DC-46A1-96A0-3E9161DAD278
- Trigger type 681: Menubar Item named "Kilo Usage Meter", class BTTTriggerTypeOtherTriggers
- TouchBar shell script: "cat ~/.hermes/scripts/kilo_usage_status.txt 2>/dev/null || echo kilo-na"
- Script update interval: 30 seconds
- On click action (UUID B2AC733E-1DCA-4C7B-A29F-2A4B1323AE98, type 59): Open URL https://app.kilo.ai/credits
- Belongs to Global app, Default preset; BTTIsPureAction true

## Concepts
- BetterTouchTool trigger
- menubar item
- TouchBar shell script
- Kilo usage meter

## Files
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
