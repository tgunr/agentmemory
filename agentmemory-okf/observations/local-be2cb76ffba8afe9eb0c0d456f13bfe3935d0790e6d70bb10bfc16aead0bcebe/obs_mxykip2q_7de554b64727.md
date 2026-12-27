---
type: FileRead
title: Read kanban_db.py: reclaim_task, reassign_task, _verify_created_cards
description: Source inspection of SQLite Kanban task lifecycle functions in hermes_cli/kanban_db.py (lines 2424-2520)
resource: agentmemory://observation/obs_mxykip2q_7de554b64727
tags: ["SQLite task lifecycle management", "claim_lock and worker process termination", "retry budget / failure counter reset", "operator reclaim and task reassignment", "phantom card verification via created_by and child links", "fileread"]
timestamp: 2026-12-22T10:35:41.810101+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

Inspected Kanban task database logic to understand operator recovery and reassignment semantics. The code shows reclaim forcibly terminating a worker's claim and resetting retry budget, reassignment requiring explicit reclaim for running tasks, and validation of cards created by a completing task to filter phantom cards. This matters for diagnosing stuck or orphaned tasks and understanding failure/retry behavior.

## Facts
- reclaim_task(conn, task_id, *, reason=None, signal_fn=None) -> bool: operator reclaim regardless of TTL; releases claim, restores source phase, resets failure counter; returns False when task is not running / nothing to reclaim.
- reclaim_task reads status, claim_lock, worker_pid, worker_started_at; calls _terminate_reclaimed_worker then a write_txn UPDATE setting status via _retry_status_for_run, NULLing claim_lock/claim_expires/worker_pid/worker_started_at with a guard on claim_lock IS prev_lock; records _record_reclaim with payload {"manual": True, ...} and calls _clear_failure_counter after commit.
- reassign_task(conn, task_id, profile, *, reclaim_first=False, reason=None) -> bool: reassign or unassign (profile=None); refuses to touch a running task unless reclaim_first releases its claim (the "this profile's model is broken" path); delegates to assign_task which handles its own txn and still-running guard; catches RuntimeError and returns False when reclaim_first was False.
- _verify_created_cards(conn, completing_task_id, claimed_ids) -> tuple[list[str], list[str]]: partitions claimed_ids into (verified, phantom); verified requires the row to exist AND created_by to equal the completing task's assignee or id, OR the card be linked as its child; never mutates; deduplicates/stripes claimed_ids via dict.fromkeys and strips whitespace.
- If the completing task row is missing, _verify_created_cards returns ([], ordered) i.e. all claimed ids treated as phantom/unverified.

## Concepts
- SQLite task lifecycle management
- claim_lock and worker process termination
- retry budget / failure counter reset
- operator reclaim and task reassignment
- phantom card verification via created_by and child links

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 4 · Confidence: 1_
