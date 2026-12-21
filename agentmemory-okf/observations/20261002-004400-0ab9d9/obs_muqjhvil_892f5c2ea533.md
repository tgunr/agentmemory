---
type: FileRead
title: Read kanban_db.py retry/goal lifecycle helpers
description: Reading lines 2334-2363 of hermes_cli/kanban_db.py
resource: agentmemory://observation/obs_muqjhvil_892f5c2ea533
tags: ["SQLite kanban state machine", "run lifecycle status mapping", "claimed event payload", "goal loop handoff", "fileread"]
timestamp: 2026-10-02T05:45:47.467931+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 2
confidence: 1
---
# Summary

The read inspected helper logic that prevents crash, timeout, or reclaim events from silently changing a reviewer run into an implementation run. It also establishes run-outcome-to-lifecycle mapping and a per-run goal status function for handoffs.

## Facts
- Read /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py with limit 30 and offset 2334, returning lines 2334-2363; the file has 4513 total lines and 196567 bytes, and the response is truncated with a hint to use offset=2364.
- The section defines _retry_status_for_run(conn, task_id, run_id=None) to return "review" when the run's latest "claimed" event payload has source_status equal to "review", otherwise "ready"; if no run_id is supplied it uses _current_run_id and returns "ready" when no run exists.
- A mapping _RUN_OUTCOME_TERMINAL_STATUS maps completed to done, review_requested to review, changes_requested to changes_requested, blocked to blocked, and dependency_wait to blocked.
- goal_run_status(conn, task_id, expected_run_id=None) begins with a docstring stating terminal handoffs bind to that run and any other ownership loss is "superseded"; the function body is not shown in this read.

## Concepts
- SQLite kanban state machine
- run lifecycle status mapping
- claimed event payload
- goal loop handoff

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 2 · Confidence: 1_
