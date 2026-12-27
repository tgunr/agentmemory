---
type: FileRead
title: Viewed task claim and failure counter logic in kanban_db_dispatch.py
description: Lines 1390-1530 of hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mxyk8eky_65b27ce432fd
tags: ["task claim and worker registration", "consecutive failures counter", "dispatch profile allowlist", "SQLite task dispatch", "fileread"]
timestamp: 2026-12-22T10:27:41.650920+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Read sections of kanban_db_dispatch.py to inspect task claim registration, failure counter management, and profile existence gating logic. The code handles claiming tasks for worker PIDs, clearing failure counters on success, and enforcing dispatch profile allowlists with fail-closed behavior.

## Facts
- File path: /home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Viewed lines 1490-1530 showing worker claim logic: checks if task is live, verifies claim_lock prefix matches host, sets worker_pid and worker_started_at on tasks and task_runs tables, appends worker_registered event
- Viewed lines 1390-1440 showing failure handling: updates consecutive_failures and last_failure_error, optionally releases claim by resetting status, claim_lock, claim_expires, worker_pid, worker_started_at where status='running'
- _clear_failure_counter resets consecutive_failures to 0 and last_failure_error to NULL on complete_task success; not called on spawn success
- _profile_exists_fn loads normalize_profile_name from hermes_cli.profiles; with kanban.dispatch_profiles set (#110995) requires assignee to be listed, fail-closed; default card only claimable by opted-in homes; allowlist gate that cannot be built claims nothing (#147531)
- Command ran in 169ms with no error

## Concepts
- task claim and worker registration
- consecutive failures counter
- dispatch profile allowlist
- SQLite task dispatch

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
