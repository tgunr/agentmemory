---
type: CommandRun
title: Inspected _route_block and review helpers in kanban_db.py
description: Grep output from hermes_cli/kanban_db.py showing task block routing and review functions
resource: agentmemory://observation/obs_mxyl5jfq_f06e0e04cc46
tags: ["Kanban task routing", "block recurrence limit", "SQLite block_kind updates", "review handoff redaction", "secret redaction", "claim ownership checks", "commandrun"]
timestamp: 2026-12-22T10:53:27.590995+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal grep inspected kanban database helpers in hermes_cli/kanban_db.py. It showed how dependency waits differ from repeated blocks that eventually route to triage, and how review handoffs redact secrets and track reviewer ownership. This context matters for changing task routing or review flow without breaking recurrence accounting.

## Facts
- Command ran grep -n "def _route_block" -A 60 hermes_cli/kanban_db.py from /home/davec/.hermes/hermes-agent and completed successfully in 142 ms.
- _route_block starts at line 3164 and takes kind, reason, source_status, prev_kind, and prev_recurrences; it returns a tuple of new_status, event_kind, set_sql, params, and payload for block_task.
- A dependency block returns new_status todo with event_kind dependency_wait and updates only block_kind; it does not enter the human blocked bucket and waits for recompute_ready.
- Callers re-kind a dependency block with no incomplete parent to needs_input before _route_block runs.
- For non-dependency blocks the SQL sets block_kind and block_recurrences; recurrences increment when prev_kind equals the incoming kind and otherwise reset to 1; when recurrences reaches BLOCK_RECURRENCE_LIMIT the route is triage with event_kind block_loop_detected and the payload includes the limit; otherwise the route is blocked with event_kind blocked.
- redact_review_value recursively redacts strings, dict values, list items, and tuple items by calling agent.redact.redact_sensitive_text with force=True for durable review handoffs.
- request_review maps running or ready to review and does not touch block recurrence accounting; it records implementer and reviewer on the event, reviewer reassigns the task, re-review defaults to the latest changes_requested provenance, and a live claim is cleared only with expected_run_id proof of ownership or force=True; it returns bool or a tuple with reason when requested.
- The tool output was truncated after the request_review signature, so the function body was not fully shown.

## Concepts
- Kanban task routing
- block recurrence limit
- SQLite block_kind updates
- review handoff redaction
- secret redaction
- claim ownership checks

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 3 · Confidence: 1_
