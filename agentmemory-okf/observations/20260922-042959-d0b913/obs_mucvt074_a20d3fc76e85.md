---
type: CommandRun
title: AppleScript window resize verification shows no size change
description: Terminal ran osascript to test setting AXSize on process 86074 window 1
resource: agentmemory://observation/obs_mucvt074_a20d3fc76e85
tags: ["AppleScript", "AXSize macOS accessibility attribute", "window resize verification", "commandrun"]
timestamp: 2026-09-22T16:21:35.665429+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A terminal command wrote and executed an AppleScript to verify window resizing on process 86074. The script set AXSize to 1500x850 but the window size remained 1920x1049 and position unchanged at 1854,83, indicating the resize operation did not take effect despite the script completing successfully.

## Facts
- AppleScript written to /tmp/hermes-verify-resize.applescript
- Target process unix id 86074, window 1
- Attempted to set AXSize attribute to {1500, 850}
- BEFORE size=1920x1049, AFTER size=1920x1049
- BEFORE pos=1854,83, AFTER pos=1854,83
- Exit code 0, no error returned

## Concepts
- AppleScript
- AXSize macOS accessibility attribute
- window resize verification

## Files
- `/tmp/hermes-verify-resize.applescript`

_Importance: 5 · Confidence: 1_
