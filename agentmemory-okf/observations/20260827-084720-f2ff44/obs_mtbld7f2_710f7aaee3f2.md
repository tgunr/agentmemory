---
type: CommandRun
title: Gateway restart and BlueBubbles connectivity check
description: Post-tool check of Hermes gateway processes and gateway.log after a --replace restart
resource: agentmemory://observation/obs_mtbld7f2_710f7aaee3f2
tags: ["Hermes gateway", "BlueBubbles", "gateway restart with --replace", "SIGTERM shutdown", "connection retry backoff", "log inspection", "commandrun"]
timestamp: 2026-08-27T14:01:53.862100+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

The terminal check confirmed a freshly started Hermes gateway with two related processes after a replace-style restart. It also exposed repeated BlueBubbles connection failures to localhost:1234 before the restart and showed shutdown and SIGTERM transitions in the log. The high BlueBubbles match count is likely contaminated by old log lines, so further log filtering would be needed to verify the new process state.

## Facts
- New gateway processes are PID 4454 (PPID 1, elapsed 00:14) and child PID 4507 (PPID 4454, elapsed 00:14), running `python -m hermes_cli.main gateway run --replace --external-supervisor`.
- The log shows gateway housekeeping started at 08:47:05 with a 60s interval and the kanban dispatcher embedded at 08:47:10 with a 60s interval.
- BlueBubbles reconnection attempts 2-6 failed to reach http://localhost:1234 between 08:47:35 and 08:59:36, with retry delays of 60s, 120s, 240s, 300s, and 300s.
- The log records SIGTERM shutdown at 09:01:14 and 09:01:39, then a clean planned --replace takeover exit at 09:01:41; shutdown contexts included under_systemd=no parent_pid=7804 and under_systemd=yes parent_pid=1.
- `grep -ci "bluebubbles" /Users/davec/.hermes/logs/gateway.log` returned 2344, but the inspected tail includes pre-restart lines, so this count does not establish that the new gateway process has zero BlueBubbles references.

## Concepts
- Hermes gateway
- BlueBubbles
- gateway restart with --replace
- SIGTERM shutdown
- connection retry backoff
- log inspection

## Files
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 4 · Confidence: 1_
