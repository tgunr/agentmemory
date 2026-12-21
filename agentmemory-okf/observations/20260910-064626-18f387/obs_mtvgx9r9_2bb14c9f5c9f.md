---
type: Error
title: Terminal notify flag rejected on foreground command
description: post_tool_call hook captured terminal tool error
resource: agentmemory://observation/obs_mtvgx9r9_2bb14c9f5c9f
tags: ["terminal command execution", "notify flag", "background vs foreground commands", "error"]
timestamp: 2026-09-10T11:52:55.454352+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A terminal command was invoked with notify=true while running in foreground mode, which is not supported. The notify option only applies to background commands; foreground results are returned directly. The intended command was a nested shell echo about rehoming the Y axis.

## Facts
- Tool: terminal
- Command attempted: nested sh -c echo "Rehomeing Y axis - this will move the Y axis to the start position"
- notify=true was passed with a foreground terminal command
- Error message: notify only applies to background commands (foreground results return directly). Either drop notify, or run as terminal(command=..., background=true, notify=...).

## Concepts
- terminal command execution
- notify flag
- background vs foreground commands

_Importance: 2 · Confidence: 1_
