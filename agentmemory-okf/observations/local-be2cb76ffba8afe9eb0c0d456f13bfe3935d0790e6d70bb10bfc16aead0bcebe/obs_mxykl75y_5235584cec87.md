---
type: CommandRun
title: Inspected block_task and promote functions in kanban_db.py
description: grep output showing block_task implementation starting at line 3074
resource: agentmemory://observation/obs_mxykl75y_5235584cec87
tags: ["task state machine", "blocked task classification", "kanban database", "task promotion and blocking", "commandrun"]
timestamp: 2026-12-22T10:37:38.566418+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal grep command inspected the block_task function in hermes_cli/kanban_db.py to understand task blocking logic. The output reveals a state-machine transition handler that moves tasks between running/ready/blocked/todo/triage, with special handling for dependency and transient block kinds, in-place classification of untyped blocked cards, and audit event logging. This matters because it defines core task lifecycle policy for the kanban system.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent, duration 644 ms, status ok, no error
- Function def block_task is at line 3074 of hermes_cli/kanban_db.py
- block_task signature: (conn, task_id, *, reason=None, kind=None, expected_run_id=None) -> bool
- Transitions running/ready -> blocked, or todo/triage via _route_block
- kind='dependency' with no incomplete parent re-kinds to 'needs_input' (sticky) to prevent context-free respawn by recompute_ready
- 'transient' block kinds count toward the loop breaker so forever-flaky tasks escalate
- Already-blocked untyped cards (block_kind IS NULL, no live run) can be classified in place when kind is supplied
- VALID_BLOCK_KINDS validation raises ValueError for invalid kind values
- Uses write_txn(conn) context manager and appends 'blocked' audit events

## Concepts
- task state machine
- blocked task classification
- kanban database
- task promotion and blocking

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 4 · Confidence: 1_
