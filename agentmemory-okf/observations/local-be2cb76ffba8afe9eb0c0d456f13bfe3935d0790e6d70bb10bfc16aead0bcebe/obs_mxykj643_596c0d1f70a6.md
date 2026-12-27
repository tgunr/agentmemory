---
type: CommandRun
title: Searched failure and retry logic in kanban module
description: Inspected kanban_db_dispatch.py lines 1170-1215 and grep results for clear_failure/retry patterns
resource: agentmemory://observation/obs_mxykj643_596c0d1f70a6
tags: ["retry logic", "failure accounting", "circuit breaker / crash accounting", "rate limiting", "protocol violation", "kanban task dispatch", "commandrun"]
timestamp: 2026-12-22T10:36:03.891588+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

Investigated failure tracking and retry mechanics in the Hermes kanban dispatch system. The command revealed that rate-limited and protocol-violation runs are handled separately from consecutive_failures, with a bounded violation budget for protocol violations. No clear_failure or reset_failure functions exist in the codebase; retry status is computed via _retry_status_for_run in kanban_db.py.

## Facts
- Command ran in /home/davec/.hermes/hermes-agent with duration 1133ms, status ok
- kanban_db_dispatch.py lines 1170-1215 show crash sweeping: rate-limited runs stamp last_failure_error without touching consecutive_failures; protocol violations use bounded violation-only budget
- Grep found retry-related references in kanban.py:519 and kanban_db.py:313, 1438, 1966, 1976, 2185, 2335, 2343, 2358
- _retry_status_for_run defined at kanban_db.py:2185; called near line 2335 with reclaim_error
- _account_crashes function counts each crash against the breaker and returns tripped task ids
- No matches found for clear_failure or _clear_failure_counter in the searched files

## Concepts
- retry logic
- failure accounting
- circuit breaker / crash accounting
- rate limiting
- protocol violation
- kanban task dispatch

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `hermes_cli/kanban.py`
- `hermes_cli/kanban_ops.py`
- `hermes_cli/kanban_db.py`

_Importance: 5 · Confidence: 1_
