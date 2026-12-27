---
type: Search
title: Inspect Hermes kanban status derivation and block command logic
description: Grepped kanban_db.py and kanban.py to map task lifecycle status transitions
resource: agentmemory://observation/obs_mxyl7oas_2e5246ee9640
tags: ["kanban task lifecycle", "SQLite event sourcing", "status transitions", "unblock loop breaker", "task_events", "search"]
timestamp: 2026-12-22T10:55:07.204577+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Grepped the Hermes kanban codebase to understand how task status is derived from lifecycle events and how the block command reports its destination. The inspection shows resume logic prefers a review marker from the newest task event while recompute_ready promotes unblocked tasks subject to sticky and failure limits. This clarifies state transitions useful for subsequent edits.

## Facts
- _resume_status_from_events is defined at hermes_cli/kanban_db.py line 1964 and returns "review" when the newest lifecycle event payload has resume_status, retry_status, or source_status equal to "review", otherwise "ready" (legacy default).
- The lookup queries task_events filtered by kinds blocked, block_loop_detected, dependency_wait, gave_up, unblocked, changes_requested, review_reopened, status, reclaimed, stale, timed_out, crashed, spawn_failed, and rate_limited, ordered by id DESC with LIMIT 1.
- recompute_ready at kanban_db.py line 1982 wakes due scheduled parks and promotes todo/blocked tasks whose parents are all done or archived; it opens its own IMMEDIATE transaction and must be called outside a write txn.
- Blocked tasks are skipped in recompute_ready when sticky (explicit kanban_block) or when consecutive_failures reaches the limit; limit precedence is max_retries greater than failure_limit greater than DEFAULT_FAILURE_LIMIT.
- _cmd_block at hermes_cli/kanban.py line 982 reports where a block landed: dependency waits map to todo, a tripped unblock-loop breaker maps to triage with needs_input vs orchestration attention wording, and explicit dependency blocks with no open parent stay blocked as needs_input.

## Concepts
- kanban task lifecycle
- SQLite event sourcing
- status transitions
- unblock loop breaker
- task_events

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`

_Importance: 3 · Confidence: 1_
