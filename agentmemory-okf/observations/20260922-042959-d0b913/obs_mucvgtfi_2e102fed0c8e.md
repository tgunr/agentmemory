---
type: CommandRun
title: Compared OpenWarp and Safari window sizes via AppleScript
description: osascript using System Events AXSize/AXPosition attributes
resource: agentmemory://observation/obs_mucvgtfi_2e102fed0c8e
tags: ["macOS Accessibility API", "AppleScript", "AXSize", "AXPosition", "window management", "commandrun"]
timestamp: 2026-09-22T16:12:07.034805+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Ran an AppleScript via osascript to read macOS Accessibility attributes (AXPosition, AXSize) for OpenWarp windows and Safari's first window. Both OpenWarp windows report identical position and size values, while Safari reports a different size, providing a data point for window dimension comparison between the two applications.

## Facts
- OpenWarp process (unix id 86074) has 2 windows, both at position 185483 with size 19201049
- Safari window 1 has AXSize 22391409
- Script executed successfully with exit code 0 and no errors

## Concepts
- macOS Accessibility API
- AppleScript
- AXSize
- AXPosition
- window management

_Importance: 3 · Confidence: 1_
