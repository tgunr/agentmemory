---
type: Error
title: SyntaxError in SQLite inspection script blocks admission checks
description: execute_code failed at compile time; no queries ran
resource: agentmemory://observation/obs_mvxv8kwb_8c8170b4544e
tags: ["SQLite inspection", "session_admissions", "worker_executions", "async_delegations", "Python SyntaxError", "PRAGMA table_info", "Hermes state database", "error"]
timestamp: 2026-11-01T13:28:34.759161+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 2
confidence: 1
---
# Summary

An inspection script meant to check session admission state in the Hermes state.db failed before any statement executed, because a stray semicolon inside a list comprehension made the code invalid Python. This is a trivial typo to fix and retry; it yields no information about admission or delegation state yet.

## Facts
- Script targeted SQLite DB at ~/.hermes/profiles/systems/state.db
- Intended queries: PRAGMA table_info and SELECT on session_admissions (for target_session_id '20261030_140842_13e155', last 5 by seq DESC), non-terminal admissions (status NOT IN ('terminal')), worker_executions (last 3 by rowid DESC), and schema of async_delegations
- session_admissions columns referenced: seq, admission_id, intent, status, outcome, owner_epoch, generation, payload_json
- Failure was SyntaxError at line 16: a stray `;` inside a list comprehension, `c.execute("PRAGMA table_info(async_delegations)");]`
- Error raised during compile in hermes_kernel_runner.py run_cell; exit_code 1, duration 0.13s, 0 tool calls made, kernel session reused (execution_count 4)
- stdout captured was 0 bytes, so no diagnostic output was produced
- Root cause of error was Python syntax, not a database or connection problem

## Concepts
- SQLite inspection
- session_admissions
- worker_executions
- async_delegations
- Python SyntaxError
- PRAGMA table_info
- Hermes state database

## Files
- `~/.hermes/profiles/systems/state.db`

_Importance: 2 · Confidence: 1_
