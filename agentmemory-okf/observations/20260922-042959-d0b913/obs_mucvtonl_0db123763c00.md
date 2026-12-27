---
type: CommandRun
title: AppleScript window resize verification shows no size change
description: Resize attempt to 1200x700 on process 86074 windows left them at 1920x1049
resource: agentmemory://observation/obs_mucvtonl_0db123763c00
tags: ["AppleScript", "AXSize attribute", "window resizing", "macOS automation", "osascript", "commandrun"]
timestamp: 2026-09-22T16:22:07.371435+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

An AppleScript was created and executed to verify window resizing on process 86074. The script attempted to set both windows to 1200x700 but they remained at 1920x1049, indicating the resize either failed silently or was not applied.

## Facts
- AppleScript written to /tmp/hermes-verify-resize2.applescript and executed via osascript
- Target process unix id: 86074
- Attempted to set AXSize attribute to {1200, 700} for windows 1 and 2
- Both windows reported BEFORE=1920x1049 and AFTER=1920x1049
- Exit code 0, no error; resize had no visible effect

## Concepts
- AppleScript
- AXSize attribute
- window resizing
- macOS automation
- osascript

## Files
- `/tmp/hermes-verify-resize2.applescript`

_Importance: 4 · Confidence: 1_
