---
type: CommandRun
title: AppleScript window resizeability check via osascript
description: Queried System Events for AXResizeable and AXGrowArea attributes on process unix id 86074
resource: agentmemory://observation/obs_mucvef1q_dde8b82268ac
tags: ["macOS Accessibility API", "osascript AppleScript", "AXResizeable", "AXGrowArea", "window resizeability", "commandrun"]
timestamp: 2026-09-22T16:10:15.083578+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Ran an AppleScript through osascript to inspect window accessibility attributes for process 86074. The script checked existence of AXResizeable and AXGrowArea on every window of the target process. Both windows are not resizeable (AXResizeable=false) despite having grow areas (AXGrowArea=true), which is relevant for determining whether window dimensions can be adjusted programmatically.

## Facts
- Executed osascript with AppleScript targeting process unix id 86074 via System Events
- Two windows were detected: win1 and win2
- Both windows report AXResizeable_exists=false and AXGrowArea_exists=true
- Command completed with exit code 0 and no error output

## Concepts
- macOS Accessibility API
- osascript AppleScript
- AXResizeable
- AXGrowArea
- window resizeability

_Importance: 3 · Confidence: 1_
