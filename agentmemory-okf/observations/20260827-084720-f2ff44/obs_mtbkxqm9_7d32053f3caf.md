---
type: CommandRun
title: Health check of 4 tui_gateway agent sessions
description: Verified parent shells, crash-loop signature, and zombie processes for Hermes gateway sessions
resource: agentmemory://observation/obs_mtbkxqm9_7d32053f3caf
tags: ["process health check", "crash loop detection", "zombie process detection", "tui_gateway", "commandrun"]
timestamp: 2026-08-27T13:49:52.254094+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic shell command to verify the health of four Hermes tui_gateway agent sessions. All four processes are running with live node parents, the error log shows zero crash-loop restart signatures, and no zombie processes were detected. This confirms the agent sessions are stable with no restart storms.

## Facts
- 4 tui_gateway processes alive: PIDs 8083 (ttys003), 31753 (ttys006), 4174 (ttys007), 41641 (ttys002)
- All 4 have live node parent processes running with --expose-gc flag
- Crash-loop count for "Starting Hermes Gateway" in /Users/davec/.hermes/logs/gateway.error.log is 0 (no restart storm)
- No defunct/zombie hermes processes found; related processes include python3.13 slash_worker (PID 25733), ssh ControlMaster connections, and bash snapshot wrapper scripts
- Error log path: /Users/davec/.hermes/logs/gateway.error.log
- Session snapshot script: /tmp/hermes-snap-200102912483.sh

## Concepts
- process health check
- crash loop detection
- zombie process detection
- tui_gateway

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/tmp/hermes-snap-200102912483.sh`

_Importance: 4 · Confidence: 1_
