---
type: CommandRun
title: Checked BetterTouchTool process and menu bar presence
description: Terminal command via osascript and ps to verify BTT is running
resource: agentmemory://observation/obs_mtmyrl3h_0b0c28e47c40
tags: ["BetterTouchTool", "AppleScript", "System Events", "macOS menu bar", "Setapp", "commandrun"]
timestamp: 2026-09-04T13:02:27.721520+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to verify BetterTouchTool is running and inspect its menu bar presence. AppleScript confirmed the app exists, and ps showed multiple BTT processes under the Setapp installation path. The menu bar extras query failed because menu bar 2 does not exist on this system, indicating BTT likely uses menu bar 1 instead.

## Facts
- AppleScript confirmed BetterTouchTool exists (returned "true")
- Six BetterTouchTool processes running from /Applications/Setapp/BetterTouchTool.app/
- Processes include main app, WidgetsExtensionSetapp.appex, BTTRelaunch, BTTFinderContextMenuSetapp.appex, AppleScriptRunner.xpc, and ShellScriptRunner.xpc
- Query for menu bar items of menu bar 2 of SystemUIServer failed with error -1719 (Invalid index)

## Concepts
- BetterTouchTool
- AppleScript
- System Events
- macOS menu bar
- Setapp

## Files
- `/Applications/Setapp/BetterTouchTool.app`

_Importance: 4 · Confidence: 1_
