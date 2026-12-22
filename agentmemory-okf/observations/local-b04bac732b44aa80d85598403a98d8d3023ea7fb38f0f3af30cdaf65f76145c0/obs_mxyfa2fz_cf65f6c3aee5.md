---
type: FileRead
title: Read restart_when_idle.py lines 240-420
description: Terminal command extracted gateway restart logic via sed
resource: agentmemory://observation/obs_mxyfa2fz_cf65f6c3aee5
tags: ["restart-when-idle", "gateway runner lifecycle", "asyncio exception handling", "drain timeout management", "fileread"]
timestamp: 2026-12-22T08:09:01.151270+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

The terminal extracted lines 240-420 from restart_when_idle.py, showing the request_restart function and its _run_restart coroutine. This code implements idempotent restart-when-idle scheduling for a gateway runner, handling drain timeouts, force events, and exception handling to keep serving or initiate shutdown based on restart state.

## Facts
- Command: sed -n 240,420p /home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py
- Function request_restart(runner, *, detached: bool, via_service: bool) -> bool schedules idempotent restart-when-idle task
- Admission stays open until runner.stop(); internal _run_restart() coroutine awaits _restart_when_idle()
- Runner state attributes include _restart_task_started, _restart_requested, _restart_detached, _restart_via_service, _restart_force_event, _stop_task, _stop_guard_entered, _detached_restart_helper_started
- Failed restart resets restart flags, restores drain timeout budgets, and may leave gateway draining without watchdog
- Exit code 75 referenced for plain stop after a failed detached restart

## Concepts
- restart-when-idle
- gateway runner lifecycle
- asyncio exception handling
- drain timeout management

## Files
- `/home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`

_Importance: 5 · Confidence: 1_
