---
type: CommandRun
title: Inspected Kanban CLI block schedule and unblock handlers
description: Terminal grep of hermes_cli/kanban.py around lines 982-1040
resource: agentmemory://observation/obs_mxyl7o2o_a6d55b9dd1d5
tags: ["Kanban CLI task orchestration", "block and unblock handlers", "dependency waiting and needs_input state", "triage unblock-loop breaker", "bulk task operations", "expected run ID validation", "deadline validation before writes", "commandrun"]
timestamp: 2026-12-22T10:55:06.912772+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

A terminal grep inspected the Kanban CLI handlers for blocking, scheduling, and unblocking tasks. The output clarifies status transitions, validation order, and orchestrator restrictions relevant to future changes or bug fixes in this workflow.

## Facts
- The command searched hermes_cli/kanban.py for definitions of _cmd_block and _cmd_unblock and printed surrounding code.
- _cmd_block at line 982 builds a reason suffix, author, and task IDs, then uses kbc.connect_closing and kb.block_task with expected_run_id from _worker_run_id_for.
- Block reporting distinguishes dependency waits that land in todo, needs_input blocks with no open parent, and triage results from an unblock-loop breaker, using task status and block kind.
- _cmd_schedule at line 1009 resolves and validates the deadline through hermes_cli.kanban_db_schedule.resolve_deadline before any writes, returning an error on ValueError.
- _cmd_schedule then calls kb.schedule_task with reason, expected_run_id, and until inside a bulk comment/apply helper.
- _cmd_unblock at line 1028 rejects execution when HERMES_KANBAN_TASK is set as orchestrator-only, requires IDs, optionally records a reason, and applies kb.unblock_task through the same bulk pattern.

## Concepts
- Kanban CLI task orchestration
- block and unblock handlers
- dependency waiting and needs_input state
- triage unblock-loop breaker
- bulk task operations
- expected run ID validation
- deadline validation before writes

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban.py`

_Importance: 2 · Confidence: 1_
