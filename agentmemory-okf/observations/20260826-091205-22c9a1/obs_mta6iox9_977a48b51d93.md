---
type: CommandRun
title: Located tq_switch.sh via terminal find command
description: Searched /Users/davec for turboquant-related scripts
resource: agentmemory://observation/obs_mta6iox9_977a48b51d93
tags: ["terminal file search", "shell script location", "commandrun"]
timestamp: 2026-08-26T14:18:29.419159+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 2
confidence: 1
---
# Summary

A terminal find command searched /Users/davec up to depth 5 for files matching tq_switch.sh, tq14*, or tq27*. It successfully located tq_switch.sh in the turboquant-mlx-work directory, confirming the script's presence.

## Facts
- Command: find /Users/davec -maxdepth 5 \( -name 'tq_switch.sh' -o -name 'tq14*' -o -name 'tq27*' \) 2>/dev/null | head -20
- Found file: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Exit code: 0

## Concepts
- terminal file search
- shell script location

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 2 · Confidence: 1_
