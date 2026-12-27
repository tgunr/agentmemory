---
type: CommandRun
title: AppleScript window attribute enumeration failed
description: osascript inspecting process unix id 86074 (warp-oss) windows
resource: agentmemory://observation/obs_mucvdmq2_01be6460c75e
tags: ["AppleScript", "osascript", "System Events window attributes", "warp-oss", "commandrun"]
timestamp: 2026-09-22T16:09:38.372947+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An osascript AppleScript was run to enumerate window attributes for process 86074 (warp-oss/Warp terminal). The script failed with error -1700 when trying to convert attribute names to text, specifically on a window titled "Settings". The terminal command itself exited with code 0.

## Facts
- Command used osascript with AppleScript to list attribute names of windows for process unix id 86074
- Process identified as application "warp-oss" with a window titled "Settings"
- AppleScript error -1700: cannot convert attribute name item to type text
- Terminal exit code was 0 despite the AppleScript execution error

## Concepts
- AppleScript
- osascript
- System Events window attributes
- warp-oss

_Importance: 3 · Confidence: 1_
