---
type: CommandRun
title: Searched kanban_dispatcher for worker command profile/turns flags
description: Ran in /Users/davec/.hermes/hermes-agent; grep found no matches
resource: agentmemory://observation/obs_mur8tzfa_691006fd8bd6
tags: ["kanban dispatcher", "worker command building", "Hermes agent CLI", "commandrun"]
timestamp: 2026-10-02T17:35:02.804022+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 3
confidence: 1
---
# Summary

Investigated how the kanban dispatcher constructs worker commands by searching for profile and max-turns configuration, but found no references in kanban_dispatcher.py. The directory listing confirms a large kanban module set exists under hermes_cli.

## Facts
- Command searched hermes_cli/kanban_dispatcher.py for "profile", "--max-turns", or "max_turns" — no matches returned
- Listed hermes_cli directory filtered for kanban files; found kanban.py, kanban_boards.py, kanban_db.py, kanban_db_connect.py, kanban_db_dispatch.py, kanban_db_graph.py, kanban_db_notify.py, kanban_db_workspace.py, kanban_decompose.py, kanban_diagnostics.py, kanban_ops.py, kanban_output.py, kanban_parser.py, kanban_pr_acceptance.py, kanban_pr_acceptance_store.py, kanban_specify.py, kanban_swarm.py, kanban_transfer.py
- Exit code 0, no errors

## Concepts
- kanban dispatcher
- worker command building
- Hermes agent CLI

## Files
- `hermes_cli/kanban_dispatcher.py`
- `hermes_cli/`

_Importance: 3 · Confidence: 1_
