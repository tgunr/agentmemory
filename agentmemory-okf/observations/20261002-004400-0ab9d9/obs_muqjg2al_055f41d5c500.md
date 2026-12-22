---
type: FileRead
title: reconcile_orphaned_running requeues zombie running tasks
description: kanban_db_dispatch.py lines 845-918, file read via read_file tool
resource: agentmemory://observation/obs_muqjg2al_055f41d5c500
tags: ["zombie task reconciliation", "claim bookkeeping recovery", "kanban task state machine", "error fingerprinting", "fileread"]
timestamp: 2026-10-02T05:44:22.937912+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read lines 845-918 of kanban_db_dispatch.py, revealing the reconcile_orphaned_running function that recovers running cards with broken claim bookkeeping (NULL claim_lock/claim_expires) caused by mid-claim crashes, manual SQL, or DB restores. Live worker PIDs are deferred; otherwise the task is requeued to ready, its run is ended as reclaimed, a comment and reconciled event are recorded. Also seen: _error_fingerprint for error grouping. This matters because orphaned running tasks would otherwise remain zombies forever since release_stale_claims requires claim_expires and detect_crashed_workers requires host-local lock + pid.

## Facts
- Function reconcile_orphaned_running(conn) -> list[str] finds running tasks where claim_lock IS NULL OR claim_expires IS NULL
- Orphaned tasks are reset to status 'ready' with claim fields cleared, leaked run ended with outcome 'reclaimed', a dispatcher comment inserted, and a 'reconciled' event appended
- Rows with a live host-local worker_pid are deferred to avoid duplicate spawns; _worker_alive check uses worker_started_at
- UPDATE is conditional: WHERE id = ? AND status = 'running' AND claim_lock IS ? AND claim_expires IS ?, rowcount must equal 1
- Helper _error_fingerprint normalizes errors by replacing pids and timestamps so same-root-cause errors group together

## Concepts
- zombie task reconciliation
- claim bookkeeping recovery
- kanban task state machine
- error fingerprinting

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
