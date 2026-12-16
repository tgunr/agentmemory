---
type: Error
title: Reminders tool failure via AppleScript
description: mcp__apple_mcp__reminders tool execution error
resource: agentmemory://observation/obs_mxlx2gqm_6949aad93d4c
tags: ["AppleScript", "osascript", "JXA (JavaScript for Automation)", "macOS automation error", "error"]
timestamp: 2026-12-13T14:05:59.230600+00:00
source: agentmemory
session_id: local-c7f7a1705115af583b21663e86ab7b46fe3ea70c1bb6f653b4d5c116c864706a
importance: 5
confidence: 1
---
# Summary

The attempt to list reminders failed because the AppleScript execution encountered a missing parameter error. This indicates an issue with how the tool invokes the osascript command or how the command is being constructed for the 'list' operation.

## Facts
- Tool: mcp__apple_mcp__reminders
- Operation: list
- Underlying mechanism: /usr/bin/osascript -l JavaScript
- Error code: -1701 (Parameter is missing)

## Concepts
- AppleScript
- osascript
- JXA (JavaScript for Automation)
- macOS automation error

_Importance: 5 · Confidence: 1_
