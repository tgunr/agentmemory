---
type: Search
title: Found last_failure_error usage across kanban codebase
description: Searched Python files in hermes-agent for last_failure_error references
resource: agentmemory://observation/obs_mxylb2x4_a8ed609ecb95
tags: ["last_failure_error field", "kanban task error tracking", "hermes_cli", "search"]
timestamp: 2026-12-22T10:57:46.120315+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A code search revealed that last_failure_error is a task field used across the kanban subsystem for tracking task execution errors. It appears in output formatting, SQL transfers, diagnostics, acceptance store updates, and validation logic, indicating it's a core part of the error tracking and task lifecycle in the Hermes agent.

## Facts
- Command: grep -rn "last_failure_error" --include=*.py . 2>/dev/null | grep -v test | grep -v "kanban_db" | head -20
- 5 files contain last_failure_error references: kanban_output.py, kanban_transfer.py, kanban_diagnostics.py, kanban_pr_acceptance_store.py, kanban_tools.py
- kanban_output.py line 21: last_failure_error is listed as a task field
- kanban_transfer.py line 86: last_failure_error set to NULL in SQL transfer
- kanban_diagnostics.py line 390: last_err extracted via _first_field from last_failure_error or last_spawn_error
- kanban_pr_acceptance_store.py line 47: SQL UPDATE sets last_failure_error for a task
- kanban_tools.py lines 439 and 826: references in validation/check logic

## Concepts
- last_failure_error field
- kanban task error tracking
- hermes_cli

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_output.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_transfer.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_diagnostics.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_pr_acceptance_store.py`
- `/home/davec/.hermes/hermes-agent/tools/kanban_tools.py`

_Importance: 4 · Confidence: 1_
