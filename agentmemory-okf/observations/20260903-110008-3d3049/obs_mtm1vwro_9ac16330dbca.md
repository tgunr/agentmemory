---
type: CommandRun
title: Restarted BetterTouchTool via osascript
description: Terminal command quit and relaunched BetterTouchTool and confirmed success
resource: agentmemory://observation/obs_mtm1vwro_9ac16330dbca
tags: ["BetterTouchTool automation", "osascript", "application restart", "commandrun"]
timestamp: 2026-09-03T21:42:02.143476+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 0.9
---
# Summary

The terminal command successfully quit and relaunched BetterTouchTool, producing a clean restart confirmation. This was likely done to refresh the application's state after a prior change or operation.

## Facts
- The command used osascript to quit the BetterTouchTool application, waited 2 seconds, reopened it with open -a "BetterTouchTool", waited 4 seconds, then echoed "restarted".
- The command exited with code 0 and returned exactly "restarted" with no error output.

## Concepts
- BetterTouchTool automation
- osascript
- application restart

_Importance: 4 · Confidence: 0.9_
