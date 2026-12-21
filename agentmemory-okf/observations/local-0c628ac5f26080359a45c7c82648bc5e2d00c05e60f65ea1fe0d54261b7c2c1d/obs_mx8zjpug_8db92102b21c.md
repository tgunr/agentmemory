---
type: FileRead
title: Read gateway restart_when_idle.py restart logic
description: Hermes agent gateway restart scheduling functions
resource: agentmemory://observation/obs_mx8zjpug_8db92102b21c
tags: ["gateway restart-when-idle", "asyncio task scheduling", "restart admission control", "drain timeout", "fileread"]
timestamp: 2026-12-04T12:54:23.128777+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

Read the restart_when_idle.py module from the Hermes agent gateway. The file contains functions for scheduling gateway restarts when idle, handling forced restarts that skip draining, service-initiated restarts for update pauses, and force restarts that stop live work immediately. This matters for understanding the gateway lifecycle and restart admission control.

## Facts
- Tool read_file read /Users/davec/.hermes/hermes-agent/gateway/restart_when_idle.py with limit 70 offset 138
- Function request_restart(runner, *, detached, via_service) schedules restart-when-idle task idempotently
- Function force_stop_budgets(runner) sets drain timeouts to 0.0 for forced restarts
- Function request_service_restart(runner) handles ordinary update pause with exit 75
- Function force_restart(runner, *, detached, via_service) starts or escalates restart stopping live work
- Restart task uses Context().run(lambda: asyncio.create_task(_run_restart())) and is excluded from _background_tasks
- Tool call succeeded with status ok, duration 16ms

## Concepts
- gateway restart-when-idle
- asyncio task scheduling
- restart admission control
- drain timeout

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`

_Importance: 5 · Confidence: 1_
