---
type: CommandRun
title: Inspect BetterTouchTool processes and ports
description: Checking for running instances and listening TCP ports
resource: agentmemory://observation/obs_mwcm0kib_c9fb0eb052c5
tags: ["process inspection", "network ports", "lsof", "BetterTouchTool", "commandrun"]
timestamp: 2026-11-11T21:06:57.103916+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 3
confidence: 1
---
# Summary

The user executed commands to identify listening TCP ports and running processes related to BetterTouchTool. This helps verify the availability of BTT services or debug port conflicts.

## Facts
- BetterTouchTool main process is running via Setapp
- Port 3550 is associated with /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
- Port 3602 is associated with BTTFinderContextMenuSetapp.appex

## Concepts
- process inspection
- network ports
- lsof
- BetterTouchTool

## Files
- `/Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool`
- `/Applications/Setapp/BetterTouchTool.app/Contents/PlugIns/BTTFinderContextMenuSetapp.appex/Contents/MacOS/BTTFinderContextMenuSetapp`

_Importance: 3 · Confidence: 1_
