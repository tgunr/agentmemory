---
type: CommandRun
title: Display resolution and OpenWarp window frame inspection
description: macOS terminal command checking screen resolution and app window geometry
resource: agentmemory://observation/obs_mucvos7s_40e74914ea8d
tags: ["macOS display resolution", "AppleScript UI scripting", "OpenWarp window frames", "system_profiler SPDisplaysDataType", "commandrun"]
timestamp: 2026-09-22T16:18:18.708121+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 2
confidence: 1
---
# Summary

A terminal command queried the macOS display resolution via system_profiler and inspected OpenWarp window frames via AppleScript/System Events. The main display is 5120x1440, and OpenWarp has two non-fullscreen windows with seemingly malformed position/size attribute output. This provides environment context for window management or display-related troubleshooting.

## Facts
- Display resolution: 5120 x 1440, Main Display: Yes
- OpenWarp process unix id 86074 has 2 windows, both fullscreen=false
- Window AXPosition/AXSize values appear concatenated (pos=185483 size=19201049)
- Command exit code 0, no error output

## Concepts
- macOS display resolution
- AppleScript UI scripting
- OpenWarp window frames
- system_profiler SPDisplaysDataType

_Importance: 2 · Confidence: 1_
