---
type: FileRead
title: Inspected kanban_db_dispatch.py suppression and spawn-budget logic
description: Read line ranges 120-175, 2020-2070, 2160-2200 of hermes_cli/kanban_db_dispatch.py via terminal sed
resource: agentmemory://observation/obs_mxud2nel_6a1af047a718
tags: ["kanban dispatch suppression", "worker exit registry", "spawn budget concurrency cap", "fileread"]
timestamp: 2026-12-19T11:56:11.133576+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

Read sections of hermes_cli/kanban_db_dispatch.py to understand dispatch suppression reporting, worker-exit registries (POSIX waitpid registry and Windows Popen fallback), and per-tick spawn budget logic that enforces per-board and host-level concurrency caps.

## Facts
- File path: ~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- describe_suppression() counts respawn_guard reasons per task (active_pr, recent_success, rate_limited, skipped_locked) plus tick-level memory_pressure; feeds "dispatcher stuck" warnings
- _recent_worker_exits: dict[int, tuple[int, float]] maps pid -> (raw_wait_status, reaped_at_epoch); TTL 600s, max 4096 entries; process-local waitpid registry
- _live_worker_procs: dict[int, subprocess.Popen] is Windows-only registry for child processes since waitpid(-1) is unavailable on Windows
- _tick_spawn_budget(conn, result, *, max_spawn, max_in_progress, board) -> tuple[bool, Optional[int]]; max_spawn is per-board concurrency cap (running + this tick's spawns), max_in_progress is host-level cap counting running workers on every other board
- Tool call succeeded with status ok, duration 191ms, no error

## Concepts
- kanban dispatch suppression
- worker exit registry
- spawn budget concurrency cap

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
