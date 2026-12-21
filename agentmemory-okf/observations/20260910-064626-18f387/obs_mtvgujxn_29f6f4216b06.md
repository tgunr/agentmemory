---
type: Error
title: terminal notify flag invalid for foreground sleep command
description: Terminal tool rejected notify=true on a foreground command
resource: agentmemory://observation/obs_mtvgujxn_29f6f4216b06
tags: ["terminal tool", "background commands", "notify parameter", "foreground vs background execution", "error"]
timestamp: 2026-09-10T11:50:48.635036+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

The terminal tool was invoked with a foreground `sleep 60` command plus `notify: true`, which is rejected because notification is only supported for background commands. The fix is either to remove the notify parameter or to run the command with `background=true` and `notify=...`. This matters because foreground waits should not request notify, and any polling/wait pattern must use background execution to get notified.

## Facts
- Command issued: sleep 60 with notify: true
- Output error: "notify only applies to background commands (foreground results return directly)"
- Suggested fixes: drop notify, or run as terminal(command=..., background=true, notify=...)
- No sleep was actually executed; the call failed validation

## Concepts
- terminal tool
- background commands
- notify parameter
- foreground vs background execution

_Importance: 2 · Confidence: 1_
