---
type: CommandRun
title: AppleScript window resize attempt fails with AXSize invalid index
description: Resizing warp-oss Settings window via System Events accessibility API
resource: agentmemory://observation/obs_mucvcqvv_1bddb6f7069f
tags: ["AppleScript", "macOS Accessibility API", "AXSize", "System Events", "window automation", "commandrun"]
timestamp: 2026-09-22T16:08:57.112209+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

An osascript AppleScript was run to query and set the AXSize accessibility attribute of the Settings window in the warp-oss process. The script failed when trying to read item 2 of the AXSize value, indicating the attribute did not return a two-element size list as expected. This suggests the window's accessibility size attribute is unavailable or malformed, blocking programmatic window resizing.

## Facts
- Command targeted process unix id 86074, identified as application process "warp-oss", window "Settings"
- Script attempted to read AXSize attribute before and after setting window size to {1000, 700}
- AppleScript error: Can't get item 2 of value of attribute "AXSize" - Invalid index (-1719)
- Exit code was 0 despite the AppleScript execution error

## Concepts
- AppleScript
- macOS Accessibility API
- AXSize
- System Events
- window automation

_Importance: 4 · Confidence: 1_
