---
type: FileRead
title: View kanban_db.py lines 1401-1445: assign_task and set_model_override
description: Inspecting task assignment and model override logic in hermes_cli/kanban_db.py
resource: agentmemory://observation/obs_mxykxvpd_12937e0d25de
tags: ["kanban task assignment", "claim lock", "model override", "SQLite transaction", "fileread"]
timestamp: 2026-12-22T10:47:30.241530+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A sed read of lines 1401-1445 in hermes_cli/kanban_db.py revealed two functions. assign_task handles profile reassignment with claim-lock protection, failure-streak reset on profile change, event logging, and post-commit notification. set_model_override manages per-task model/provider overrides (clearable, dispatch-time application) via a shared _set_task_override helper.

## Facts
- assign_task(conn, task_id, profile) canonicalizes profile via _canonical_assignee and raises RuntimeError if task is running under a claim (claim_lock is not None and status == "running").
- When reassigning to a different profile, consecutive_failures reset to 0 and last_failure_error cleared to NULL; same-profile reassign leaves failure streak intact.
- assign_task appends an "assigned" event with {"assignee": profile, "from": row["assignee"]} and notifies subscribers after commit.
- set_model_override(conn, task_id, model, provider=None) sets per-task model/provider override; empty model clears both; allowed while running (applies on next dispatch).
- set_model_override validates via _validate_model_override and delegates to _set_task_override with event "model_override_set".

## Concepts
- kanban task assignment
- claim lock
- model override
- SQLite transaction

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db.py`

_Importance: 4 · Confidence: 1_
