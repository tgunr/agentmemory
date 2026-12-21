---
type: CommandRun
title: Terminal notify parameter used incorrectly on foreground command
description: User attempted to run a shell echo command with notify=true in foreground mode
resource: agentmemory://observation/obs_mtvgyh5y_4aef613d4c28
tags: ["terminal command execution", "notify parameter", "background commands", "commandrun"]
timestamp: 2026-09-10T11:53:51.714262+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 3
confidence: 1
---
# Summary

A terminal command was invoked with notify=true while running in foreground mode. The tool rejected the request because the notify option is only valid for background commands; foreground results are returned directly. The user must either remove notify or set background=true to use notifications.

## Facts
- Command executed: sh -c 'sh -c "echo \"Rehomeing Y axis - this will move the Y axis to the start position\""'
- notify parameter was set to true
- Error returned: notify only applies to background commands (foreground results return directly). Either drop notify, or run as terminal(command=..., background=true, notify=...).
- Timeout was set to 60 seconds

## Concepts
- terminal command execution
- notify parameter
- background commands

_Importance: 3 · Confidence: 1_
