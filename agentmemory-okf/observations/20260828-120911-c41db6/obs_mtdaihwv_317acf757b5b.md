---
type: CommandRun
title: Cleaned stale desktop-ssh sockets and confirmed Hermes PID
description: post_tool_call hook terminal execution
resource: agentmemory://observation/obs_mtdaihwv_317acf757b5b
tags: ["desktop-ssh control sockets", "process PID verification", "recursive directory cleanup", "commandrun"]
timestamp: 2026-08-28T18:33:37.324656+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Cleaned stale desktop-ssh control sockets and directories under ~/.hermes/desktop-ssh/, then confirmed the Hermes application process is still running with PID 46073. The directory is now empty, indicating the cleanup succeeded.

## Facts
- Removed stale contents of ~/.hermes/desktop-ssh/* via rm -rf
- Directory ~/.hermes/desktop-ssh/ exists and is empty (only . and .. entries)
- Hermes app process PID 46073 is still alive
- Command was flagged for recursive delete and auto-approved by smart approval

## Concepts
- desktop-ssh control sockets
- process PID verification
- recursive directory cleanup

## Files
- `~/.hermes/desktop-ssh/`

_Importance: 5 · Confidence: 1_
