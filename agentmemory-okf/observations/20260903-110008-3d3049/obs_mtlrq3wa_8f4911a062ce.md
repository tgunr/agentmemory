---
type: CommandRun
title: BTT Kilo Usage Meter trigger configuration created
description: BetterTouchTool touch bar trigger for Kilo AI credit usage
resource: agentmemory://observation/obs_mtlrq3wa_8f4911a062ce
tags: ["BetterTouchTool", "BTT trigger", "touch bar widget", "commandrun"]
timestamp: 2026-09-03T16:57:35.285836+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command wrote a BetterTouchTool trigger JSON config for a "Kilo Usage Meter" touch bar widget, then validated and minified it with Python. The trigger displays Kilo AI usage status from a local script file and links to the credits page on click.

## Facts
- Created /tmp/btt_kilo_trigger.json with BTT trigger type 681, class BTTTriggerTypeOtherTriggers
- Trigger runs shell script: cat ~/.hermes/scripts/kilo_usage_status.txt 2>/dev/null || echo 'kilo: n/a' every 60 seconds
- Click action (BTTPredefinedActionType 195) opens https://app.kilo.ai/credits
- JSON validated and minified via Python to /tmp/btt_kilo_trigger_min.json, exit code 0

## Concepts
- BetterTouchTool
- BTT trigger
- touch bar widget

## Files
- `/tmp/btt_kilo_trigger.json`
- `/tmp/btt_kilo_trigger_min.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 3 · Confidence: 1_
