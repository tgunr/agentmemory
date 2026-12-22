---
type: CommandRun
title: Inspected worker concurrency constants and system resources
description: Ran grep on hermes_cli/kanban_db_dispatch.py plus free and nproc
resource: agentmemory://observation/obs_mxudh0v0_88d7a0cccf7b
tags: ["memory guard worker concurrency", "in-progress floor ceiling clamp", "memoria guarda trabajador concurrencia", "commandrun"]
timestamp: 2026-12-19T12:07:21.756758+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to locate memory-guard and in-progress concurrency constants in hermes_cli/kanban_db_dispatch.py and check system resources. Found MEMORY_GUARD_MB_PER_WORKER set to 512 MB with floor 2 and ceiling 8, meaning worker count is clamped between 2 and 8 based on total memory divided by 512 MB. The machine has 204GB RAM and 56 cores.

## Facts
- MEMORY_GUARD_MB_PER_WORKER = 512 at line 1668
- DERIVED_MAX_IN_PROGRESS_FLOOR = 2 at line 1672
- DERIVED_MAX_IN_PROGRESS_CEILING = 8 at line 1673
- Worker count logic: clamp(MemTotal / MEMORY_GUARD_MB_PER_WORKER, FLOOR, CEILING)
- System has 204GB total memory and 56 CPU cores
- Command exited with code 0, no error

## Concepts
- memory guard worker concurrency
- in-progress floor ceiling clamp
- memoria guarda trabajador concurrencia

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
