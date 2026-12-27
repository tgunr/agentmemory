---
type: CommandRun
title: macOS window inspection via AppleScript
description: Terminal executed osascript to query System Events for process 86074 windows
resource: agentmemory://observation/obs_mucvd70g_9ece0a8c8d99
tags: ["AppleScript", "System Events accessibility API", "macOS window inspection", "osascript", "commandrun"]
timestamp: 2026-09-22T16:09:18.010965+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

A terminal command used osascript and AppleScript to interrogate the macOS System Events accessibility API for windows belonging to process unix id 86074. The script returned two windows, both titled "Settings" with standard window role and subrole, indicating the target application has two Settings windows open.

## Facts
- Process with unix id 86074 has exactly 2 windows
- Both windows are role=AXWindow, subrole=AXStandardWindow, title=Settings
- Command exit code was 0 with no error output

## Concepts
- AppleScript
- System Events accessibility API
- macOS window inspection
- osascript

_Importance: 3 · Confidence: 1_
