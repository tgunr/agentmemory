---
type: CommandRun
title: Search assignee handling and decomposer modules in hermes-cli
description: Grep of hermes_cli/kanban_diagnostics.py for assignee plus listing of files matching "decompos"
resource: agentmemory://observation/obs_mupvj8du_9bdfa59f84ea
tags: ["kanban diagnostics", "assignee profile resolution", "spawn_failed task handling", "kanban decomposer", "hermes_cli", "commandrun"]
timestamp: 2026-10-01T18:35:00.014889+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A grep was run over hermes_cli/kanban_diagnostics.py for assignee references and over hermes_cli/*.py, tools/*.py, agent/*.py for "decompos". It revealed assignee/profile validation logic for spawn_failed tasks and enumerated the kanban decomposer-related modules. This helps locate where task assignment diagnostics and decomposition behavior are implemented.

## Facts
- kanban_diagnostics.py line 391 reads assignee via _task_field(task, "assignee")
- Lines 401-422 handle the spawn_failed case when assignee is set and not "default", constructing doctor/auth commands as f"hermes -p {assignee} doctor" and f"hermes -p {assignee} auth", and advise fixing the assignee profile's provider credentials/model to unblock the task
- Line 685 notes the check catches typo'd assignees, deleted profiles, and down external workers
- Lines 694-735 validate the assignee (empty check at 695) and return a payload including current_assignee and assignee with threshold_seconds, reporting that the assignee is misspelled, the profile was deleted, or the external worker pool for the lane is down
- Files containing "decompos" in hermes_cli: config_defaults.py, console_engine.py, kanban_db_graph.py, kanban_db_workspace.py, kanban_db.py, kanban_decompose.py, kanban_diagnostics.py, kanban_parser.py, kanban_specify.py, kanban.py

## Concepts
- kanban diagnostics
- assignee profile resolution
- spawn_failed task handling
- kanban decomposer
- hermes_cli

## Files
- `hermes_cli/kanban_diagnostics.py`
- `hermes_cli/kanban_decompose.py`
- `hermes_cli/kanban_db.py`
- `hermes_cli/kanban_parser.py`
- `hermes_cli/kanban_specify.py`

_Importance: 2 · Confidence: 1_
