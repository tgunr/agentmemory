---
type: Error
title: Terminal command timeout exceeds maximum foreground limit
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mti6rdbc_2acea9d02803
tags: ["terminal timeout", "foreground command limit", "background execution", "session consolidation", "error"]
timestamp: 2026-09-01T04:47:23.682098+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 4
confidence: 1
---
# Summary

A terminal command to execute a Python session consolidation script was rejected because the requested 900-second timeout exceeded the 600-second maximum for foreground commands. The system recommends running the command in the background with notification on completion instead.

## Facts
- Command: python3 ~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py --bundle ~/data/consolidated-okf/bundle --source claude 2>/tmp/write_sessions_err.log | tail -3
- Requested timeout: 900 seconds
- Maximum allowed foreground timeout: 600 seconds
- Error message: "Foreground timeout 900s exceeds the maximum of 600s. Use background=true with notify_on_complete=true for long-running commands."
- Stderr redirected to /tmp/write_sessions_err.log

## Concepts
- terminal timeout
- foreground command limit
- background execution
- session consolidation

## Files
- `~/.hermes/skills/session-consolidation/scripts/write_okf_sessions.py`
- `~/data/consolidated-okf/bundle`
- `/tmp/write_sessions_err.log`

_Importance: 4 · Confidence: 1_
