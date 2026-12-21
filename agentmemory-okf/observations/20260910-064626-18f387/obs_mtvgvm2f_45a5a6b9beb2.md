---
type: Error
title: Terminal notify parameter error for foreground command
description: Attempted to run `cd /Users/davec` with notify flag but command was foreground
resource: agentmemory://observation/obs_mtvgvm2f_45a5a6b9beb2
tags: ["terminal tool parameters", "background vs foreground command execution", "notify parameter", "error"]
timestamp: 2026-09-10T11:51:38.086223+00:00
source: agentmemory
session_id: 20260910_064626_18f387
importance: 1
confidence: 1
---
# Summary

A terminal command to change directory to /Users/davec was attempted with a notify parameter. The call errored because notify is only valid for background commands, so the change of directory never happened. Future terminal calls should drop notify for foreground commands or explicitly set background=true.

## Facts
- Tool call was terminal with command `cd /Users/davec` and notify=true, timeout=60
- Error: "notify only applies to background commands (foreground results return directly). Either drop notify, or run as terminal(command=..., background=true, notify=...)."
- No command was executed; the call failed before execution due to invalid parameter combination

## Concepts
- terminal tool parameters
- background vs foreground command execution
- notify parameter

## Files
- `/Users/davec`

_Importance: 1 · Confidence: 1_
