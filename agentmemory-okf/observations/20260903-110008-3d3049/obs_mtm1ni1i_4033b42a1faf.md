---
type: CommandRun
title: Extracted Kilo Usage Meter BTT config from JSON
description: Ran python3 to locate UUID F79EF3C3 in /tmp/kilo_trig.json
resource: agentmemory://observation/obs_mtm1ni1i_4033b42a1faf
tags: ["BetterTouchTool", "JSON parsing", "Kilo AI usage meter", "macOS touch bar script", "commandrun"]
timestamp: 2026-09-03T21:35:29.811302+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

A python3 one-liner loaded /tmp/kilo_trig.json and searched for the UUID F79EF3C3, printing 3000 characters of context around the match. The output revealed a BetterTouchTool configuration defining the 'Kilo Usage Meter' menubar trigger, an associated action to open the Kilo credits URL, and a touch bar shell script that reads ~/.hermes/scripts/kilo_usage_status.txt every 60 seconds. This matters because it surfaces how Kilo AI usage metering is wired into the system's BTT setup.

## Facts
- Command searched /tmp/kilo_trig.json for substring 'F79EF3C3', found at index 13499
- Extracted JSON contains BetterTouchTool trigger config with UUID F79EF3C3-39DC-46A1-96A0-3E9161DAD278 named 'Menubar Item: Kilo Usage Meter'
- Trigger action UUID B2AC733E-1DCA-4C7B-A29F-2A4B1323AE98 opens https://app.kilo.ai/credits
- Touch bar script runs: cat ~/.hermes/scripts/kilo_usage_status.txt 2>/dev/null || echo 'kilo: n/a', update interval 60s
- Command exited with code 0, no error

## Concepts
- BetterTouchTool
- JSON parsing
- Kilo AI usage meter
- macOS touch bar script

## Files
- `/tmp/kilo_trig.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
