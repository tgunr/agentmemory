---
type: CommandRun
title: macOS AX inspection of warp-oss Settings windows
description: osascript AppleScript querying System Events for process unix id 86074
resource: agentmemory://observation/obs_mucv61zf_44429f29bfd6
tags: ["macOS Accessibility API (AX)", "AppleScript System Events window inspection", "window resize affordance / AXGrowArea", "commandrun"]
timestamp: 2026-09-22T16:03:44.904614+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Ran an osascript AppleScript against System Events to enumerate windows of the warp-oss process and read macOS Accessibility (AX) attributes. The script confirmed two "Settings" windows, both standard and non-modal, but found no AXGrowArea and could not coerce AXResizeable to text, leaving the resizeability of these windows unresolved. This matters for determining whether the warp-oss Settings windows can be resized programmatically.

## Facts
- Target process: unix id 86074, bundle/app name "warp-oss"
- Two windows found, both titled "Settings", AXSubrole=AXStandardWindow, AXModal=false
- AXGrowArea attribute reports missing (no resize grip affordance exposed)
- AXResizeable attribute is unreadable via AppleScript: "Can't make «class valL» of «class attr» \"AXResizeable\" ... into type Unicode text"
- Raw AXFrame/AXSize/AXPosition returned as unparsed integers (e.g. AXSize=19201049)

## Concepts
- macOS Accessibility API (AX)
- AppleScript System Events window inspection
- window resize affordance / AXGrowArea

_Importance: 4 · Confidence: 1_
