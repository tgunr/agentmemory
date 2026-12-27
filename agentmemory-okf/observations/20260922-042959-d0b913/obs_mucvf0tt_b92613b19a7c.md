---
type: CommandRun
title: macOS AX introspection of warp-oss Settings window
description: Querying accessibility attributes via osascript/System Events for process unix id 86074
resource: agentmemory://observation/obs_mucvf0tt_b92613b19a7c
tags: ["macOS Accessibility API (AX)", "osascript System Events window introspection", "warp-oss window attributes", "commandrun"]
timestamp: 2026-09-22T16:10:43.308787+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An AppleScript executed through osascript queried macOS accessibility attributes for the first window of process unix id 86074, identified as the Warp application ("warp-oss"). The script read AXResizeable, AXGrowArea, and AXMain on the window titled "Settings". AXResizeable could not be retrieved, AXGrowArea returned missing value, and AXMain is true, confirming this is the application's main window.

## Facts
- Target process unix id 86074 is application "warp-oss", window titled "Settings"
- AXResizeable attribute read failed: "Can't get attribute AXResizeable of window Settings"
- AXGrowArea attribute returned "missing value"
- AXMain attribute is "true"
- osascript exit code 0, no error

## Concepts
- macOS Accessibility API (AX)
- osascript System Events window introspection
- warp-oss window attributes

## Files
- `none`

_Importance: 3 · Confidence: 1_
