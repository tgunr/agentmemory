---
type: CommandRun
title: Search for iteration budget and kanban logic
description: Investigating how max_iterations and kanban tasks interact
resource: agentmemory://observation/obs_mxosylj2_0f5f3965d0ec
tags: ["iteration budget", "kanban task management", "turn finalization", "max_iterations_reached", "commandrun"]
timestamp: 2026-12-15T14:34:18.878552+00:00
source: agentmemory
session_id: local-0a51e9fb6842eefe47b3205b1c3e33d2f2d291e0b0147cb8d82a5873906e4bd8
importance: 5
confidence: 1
---
# Summary

The agent executed a grep command to locate how iteration limits and kanban task management are implemented. The results show a connection between the agent's max iteration limit and the recording of kanban task budget exhaustion in turn finalizers.

## Facts
- Searched for "max_iterations", "iteration budget", and "Iteration budget" within python and yaml files, filtered by "kanban".
- Identified `agent/turn_finalizer.py` as a key file that records `max_iterations_reached` and uses `_record_kanban_budget_exhausted`.
- Found `agent/kanban_turn_recovery.py` handles terminal turn exit prefixes including "max_iterations_reached".
- Found references to iteration budget exhaustion in `hermes_cli/kanban_db.py`.

## Concepts
- iteration budget
- kanban task management
- turn finalization
- max_iterations_reached

## Files
- `agent/turn_finalizer.py`
- `agent/kanban_turn_recovery.py`
- `hermes_cli/kanban_db.py`
- `tests/tools/test_delegate_kanban_isolation.py`

_Importance: 5 · Confidence: 1_
