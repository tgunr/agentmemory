---
type: CommandRun
title: Interrupted find command for warp files
description: Terminal search for files named warp under /Users/davec was interrupted.
resource: agentmemory://observation/obs_mufzat4i_4ee405b456b4
tags: ["Unix find", "file name search", "command interruption", "SIGINT", "commandrun"]
timestamp: 2026-09-24T20:22:43.696405+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 1
confidence: 1
---
# Summary

A terminal search for files named warp under /Users/davec was interrupted before completing, so no results were captured. The exit code 130 indicates the command was interrupted/terminated.

## Facts
- Ran terminal command: find /Users/davec -name "warp" -type f 2>/dev/null | head -20
- Command output was only "[Command interrupted]" with exit code 130.
- No matching file paths were returned in the captured output.
- Exit code 130 typically indicates termination by SIGINT.

## Concepts
- Unix find
- file name search
- command interruption
- SIGINT

## Files
- `/Users/davec`

_Importance: 1 · Confidence: 1_
