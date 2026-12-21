---
type: CommandRun
title: SQLite query: zero session admissions for session 20261030_140842_13e155
description: Inspected session_admissions and worker/delegation table schemas in systems profile state.db
resource: agentmemory://observation/obs_mvxv8odo_3383ab1c813d
tags: ["SQLite introspection", "session_admissions state machine", "worker_executions / worker_receipts", "async_delegations", "PRAGMA table_info", "Hermes state.db diagnostics", "owner_epoch / generation fencing", "commandrun"]
timestamp: 2026-11-01T13:28:39.269805+00:00
source: agentmemory
session_id: local-c798b807ec45a329e5ddb492ad026a476129607487a7ecffa7d8b7c930295a82
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic SQLite query against the systems profile state database to check whether the targeted session had any admission records. The session has zero admissions and there are no non-terminal admissions anywhere in the table, while the schema dump reveals the worker execution, receipt, and async delegation tables available for further tracing.

## Facts
- Database path: ~/.hermes/profiles/systems/state.db (opened via Python sqlite3 + pathlib.Path.home())
- Target session id queried: 20261030_140842_13e155
- session_admissions rows for that target_session_id: 0 (query ordered by seq DESC LIMIT 5)
- No non-terminal admissions globally: SELECT ... FROM session_admissions WHERE status<>'terminal' returned []
- session_admissions columns used: seq, admission_id, intent, status, outcome, owner_epoch, generation, payload_json
- worker_executions columns: execution_id, session_id, kind, owner_epoch, generation, status, adoption_digest, last_sequence
- worker_receipts columns: execution_id, sequence, payload_digest, result_json
- async_delegations columns: delegation_id, origin_session, origin_ui_session_id, parent_session_id, state, dispatched_at, completed_at, updated_at, event_json, result_json, delivery_state, delivery_attempts, delivered_at, owner_pid, owner_started_at, task_json, delivery_claim, delivery_claimed_at, origin_session_id, owner_execution_id
- Execution succeeded with exit_code 0; kernel mode session, reused=true, execution_count=5, no stdout truncation (642 bytes)

## Concepts
- SQLite introspection
- session_admissions state machine
- worker_executions / worker_receipts
- async_delegations
- PRAGMA table_info
- Hermes state.db diagnostics
- owner_epoch / generation fencing

## Files
- `~/.hermes/profiles/systems/state.db`

_Importance: 3 · Confidence: 1_
