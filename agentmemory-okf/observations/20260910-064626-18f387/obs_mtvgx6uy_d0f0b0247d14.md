---
type: Error
title: terminal notify=true rejected on foreground command
description: post_tool_call hook for terminal tool invocation
resource: agentmemory://observation/obs_mtvgx6uy_d0f0b0247d14
tags: ["terminal tool", "notify parameter", "background commands", "foreground commands", "error"]
timestamp: 2026-09-10T11:52:51.699352+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 3
confidence: 1
---
# Summary

The terminal tool was called with notify=true on a foreground command, which the system rejected. The notify parameter is exclusively for background commands; foreground results are returned immediately. To use notify, the command must be run with background=true.

## Facts
- Command attempted: sh -c 'sh -c "sh -c \"echo \\\"Rehomeing Y axis - this will move the Y axis to the start position\\\""'
- Input parameter notify was set to true
- Error returned: notify only applies to background commands (foreground results return directly). Either drop notify, or run as terminal(command=..., background=true, notify=...).
- Foreground terminal results return directly; notify is only valid with background=true

## Concepts
- terminal tool
- notify parameter
- background commands
- foreground commands

_Importance: 3 · Confidence: 1_
