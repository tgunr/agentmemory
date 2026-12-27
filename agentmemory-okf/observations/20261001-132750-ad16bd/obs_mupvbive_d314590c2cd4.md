---
type: CommandRun
title: Inspected dead worker exit classification in kanban dispatcher
description: Read lines 1060-1130 of hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mupvbive_d314590c2cd4
tags: ["worker exit classification", "kanban dispatcher", "reclaim bookkeeping", "_DeadWorker", "protocol violation", "rate-limited quota requeue", "terminal provider error", "exit trailer log", "commandrun"]
timestamp: 2026-10-01T18:29:00.359584+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Inspection of kanban_db_dispatch.py clarified how dead worker exits are classified and booked for reclaim. The logic distinguishes protocol violations, rate-limited quota requeues, terminal provider failures, and ordinary crashes with specific error text and metadata.

## Facts
- Command ran sed -n '1060,1130p' hermes_cli/kanban_db_dispatch.py after cd ~/.hermes/hermes-agent and exited 0.
- The inspected function is _classify_dead_worker_exit(pid, claimer, *, task_id=None, board=None), returning a _DeadWorker for reclaim bookkeeping before folding in the worker's own output text.
- It first calls _classify_worker_exit(pid); if the result is unknown and task_id is set, it reads _worker_log_exit_code(task_id, board=board) and, when a logged code exists, converts it with _exit_code_kind(logged).
- A clean_exit is mapped to _PROTOCOL_VIOLATION_ERROR with status protocol_violation and payload containing pid, claimer, exit_code, and protocol_violation=True; the durable protocol_violation marker feeds _protocol_violation_streak and _end_run copies that payload into run metadata.
- The comment says rc=0 while still running usually means work succeeded and only paperwork was skipped, with a corrective sentence reaching the retry worker via build_worker_context.
- A rate_limited exit is mapped to status rate_limited and rate_limited=True with a message that the pid exited rate-limited due to a quota wall and was requeued without counting a failure; it is released to the source phase so a long quota window cannot trip the breaker.
- A terminal_provider exit is mapped to status crashed with terminal_provider=True and payload including exit_kind; the message says the provider rejected this profile's credential or model and that configuration must be fixed before unblocking.
- The comment says the worker classified its own provider failure as unhealable, such as a revoked credential or missing model, so _account_crashes trips the breaker immediately instead of after failure_limit.
- For nonzero_exit the error text is pid plus exited with code; for signaled it is pid plus killed by signal; otherwise it is pid not alive.
- The fallback event payload contains pid and claimer, and adds exit_kind and exit_code when code is not None and kind is not unknown; the returned status is crashed.
- The docstring notes the reap registry only knows children of this process, so a per-tick dispatcher reads the exit trailer the worker left in its log, giving the same death booking as the gateway-embedded dispatcher; a worker that never reached its exit epilogue, such as one killed or OOM-killed, leaves no trailer and remains a plain crash.

## Concepts
- worker exit classification
- kanban dispatcher
- reclaim bookkeeping
- _DeadWorker
- protocol violation
- rate-limited quota requeue
- terminal provider error
- exit trailer log
- _account_crashes breaker

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
