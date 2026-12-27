---
type: CommandRun
title: Checked warp-oss process and openwarp shutdown logs
description: Diagnostic terminal command confirmed no warp-oss process and reviewed recent application logs.
resource: agentmemory://observation/obs_muctah2k_60e6370d376e
tags: ["warp-oss", "openwarp.log", "terminal server shutdown", "SQLite writer thread", "Hoverable MouseMoved synthetic events", "EPIPE child shell process", "DoneWithNoExecution", "commandrun"]
timestamp: 2026-09-22T15:11:11.848891+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A post-tool diagnostic checked whether warp-oss was running and reviewed recent openwarp.log entries. No matching process was found, and the logs show repeated Hoverable MouseMoved warnings followed by a clean shutdown sequence for the terminal server, SQLite writer, and windows.

## Facts
- Command checked for running warp-oss processes with pgrep -fl "warp-oss" and read the last 25 lines of /Users/davec/Library/Logs/openwarp.log, masking JWT-like strings and truncating lines to 260 characters.
- pgrep produced no output, so no warp-oss process matched at check time.
- Logs at 2026-09-22T15:02:12Z to 15:02:13Z repeatedly warned: Not handling MouseMoved event in Hoverable due to back-to-back synthetic events.
- At 2026-09-22T15:02:28Z logs recorded dispatching global action for root_view:update_quake_mode_state and active window changed: None.
- At 2026-09-22T15:08:22Z logs recorded application will terminate, SQLite writer thread shutdown in 13.955333ms, terminal server teardown, WindowId(0) and WindowId(1) closing, and blocks finishing with state DoneWithNoExecution.
- Shutdown logs also included warnings for EPIPE when trying to kill child shell process and noted the alternate screen was already inactive.

## Concepts
- warp-oss
- openwarp.log
- terminal server shutdown
- SQLite writer thread
- Hoverable MouseMoved synthetic events
- EPIPE child shell process
- DoneWithNoExecution

## Files
- `/Users/davec/Library/Logs/openwarp.log`

_Importance: 4 · Confidence: 1_
