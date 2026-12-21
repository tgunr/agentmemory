---
type: CommandRun
title: Terminal notify param error for Y-axis rehome echo command
description: Foreground terminal call included notify=true, which is invalid for background-only notifications
resource: agentmemory://observation/obs_mtvgvx3u_c34e5a31a0b5
tags: ["terminal command execution", "notify parameter", "background vs foreground commands", "tool usage error handling", "commandrun"]
timestamp: 2026-09-10T11:51:52.406743+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 2
confidence: 1
---
# Summary

A terminal command meant to print a message about rehoming the Y axis failed because the call included notify=true while running in the foreground. The tool rejected the invocation with an API usage error rather than executing the echo. The agent needs to rerun the command without notify or in background mode.

## Facts
- Command executed: sh -c 'echo "Rehomeing Y axis - this will move the Y axis to the start position"'
- Command failed before running because notify was set to true on a foreground terminal call
- Error states notify only applies to background commands; foreground results return directly
- Valid fixes: drop the notify parameter entirely, or run with background=true and notify set

## Concepts
- terminal command execution
- notify parameter
- background vs foreground commands
- tool usage error handling

_Importance: 2 · Confidence: 1_
