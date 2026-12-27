---
type: FileRead
title: Read _reclaim_dead_workers in kanban_db_dispatch.py
description: Lines 1146-1213 of /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjh9pf_45bad9fc9849
tags: ["dead worker reclamation", "kanban task crash recovery", "PID liveness check", "SQLite write transaction", "fileread"]
timestamp: 2026-10-02T05:45:19.199654+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 6
confidence: 1
---
# Summary

Read the _reclaim_dead_workers function, which scans running kanban tasks, detects workers whose OS processes have died, and reclaims them by resetting ownership fields, ending their runs, recording events, and separating rate-limited/protocol-violation cases from plain crashes. This is core crash-recovery logic for the kanban dispatch system.

## Facts
- Function _reclaim_dead_workers(conn, board=None) returns _CrashSweep and releases host-local running tasks whose worker PID is dead.
- Queries tasks WHERE status = 'running' AND worker_pid IS NOT NULL within a write transaction.
- Skips rows whose claim_lock does not start with the host prefix, or are within the launch-window grace period (_resolve_crash_grace_seconds).
- Uses _worker_alive(pid, worker_started_at) to check PID liveness, and _classify_dead_worker(pid, claim_lock, task_id, board) to classify dead workers.
- Updates task status to retry_status, clears claim_lock, claim_expires, worker_pid, worker_started_at where status='running' AND worker_pid matches AND claim_lock matches.
- Calls _kb._end_run and _kb._append_event for each reclaimed task, and stamps last_failure_error (truncated to 500 chars) without touching consecutive_failures for rate_limited or protocol_violation cases.
- Populates sweep.exited_hook_payloads, sweep.rate_limited, sweep.crashed, and sweep.crash_details.

## Concepts
- dead worker reclamation
- kanban task crash recovery
- PID liveness check
- SQLite write transaction

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 6 · Confidence: 1_
