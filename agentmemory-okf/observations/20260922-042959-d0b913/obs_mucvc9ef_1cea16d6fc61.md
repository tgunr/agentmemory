---
type: CommandRun
title: AppleScript window resize attempt fails on reserved keyword `it`
description: osascript targeting process unix id 86074 via System Events
resource: agentmemory://observation/obs_mucvc9ef_1cea16d6fc61
tags: ["AppleScript", "osascript", "macOS accessibility API", "AXResizeable", "window automation", "commandrun"]
timestamp: 2026-09-22T16:08:34.454428+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An AppleScript run via osascript attempted to read the AXResizeable attribute of a window and then resize it to 1200x800. The script failed with a syntax error because `it` is a reserved keyword in AppleScript and cannot serve as a loop variable in the `repeat with it in rv` construct. The resize was never attempted.

## Facts
- Command used osascript with AppleScript to inspect AXResizeable and resize window 1 of process unix id 86074 to 1200x800
- AppleScript syntax error: Expected variable name or property but found "it" (-2741) at lines 371-373
- `it` is a reserved keyword in AppleScript and cannot be used as a repeat loop variable
- The resize operation was not reached because the script failed during the AXResizeable enumeration block
- Terminal exit code was 0 despite the AppleScript error appearing in output

## Concepts
- AppleScript
- osascript
- macOS accessibility API
- AXResizeable
- window automation

_Importance: 3 · Confidence: 1_
