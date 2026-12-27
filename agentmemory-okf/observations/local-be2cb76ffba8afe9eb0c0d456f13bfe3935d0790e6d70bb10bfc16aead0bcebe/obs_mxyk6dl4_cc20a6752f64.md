---
type: CommandRun
title: Extracted unblock_task and reopen_review_task from kanban_db.py
description: grep output showing task state-transition logic in Hermes CLI kanban DB
resource: agentmemory://observation/obs_mxyk6dl4_cc20a6752f64
tags: ["task state machine", "kanban DB", "unblock_task", "parent gating", "SQLite task queue", "commandrun"]
timestamp: 2026-12-22T10:26:07.048990+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal grep extracted the source of unblock_task and the start of reopen_review_task from the Hermes kanban SQLite module. The code shows deliberate state-machine semantics: unblock resets the failure budget but preserves block-loop counters to avoid amnesia loops, while review reopen preserves those counters since review is not a block. This matters for understanding task lifecycle and invariant recovery in the agent's task queue.

## Facts
- Command ran: grep -n "def unblock_task" -A 60 hermes_cli/kanban_db.py | head -90
- unblock_task defined at line 3506 in /home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py
- unblock_task transitions blocked/scheduled tasks to their resumable phase, re-gated by parent completion via _landing_status_after_parents
- block_kind and block_recurrences survive unblock intentionally to prevent unbounded cron-unblock/re-block loops
- consecutive_failures is reset on unblock as a fresh retry budget
- reopen_review_task defined at line 3550, transitions review -> ready/todo and restores implementer from review_requested event
- reopen_review_task preserves consecutive_failures and block loop counter

## Concepts
- task state machine
- kanban DB
- unblock_task
- parent gating
- SQLite task queue

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
