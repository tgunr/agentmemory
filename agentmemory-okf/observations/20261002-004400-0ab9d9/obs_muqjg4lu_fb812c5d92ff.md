---
type: FileRead
title: Read kanban_db_dispatch.py task dispatch logic
description: Lines 2150-2232 of kanban task dispatch module
resource: agentmemory://observation/obs_muqjg4lu_fb812c5d92ff
tags: ["kanban task dispatch", "default assignee", "reclaim phase", "spawn budget concurrency control", "SQLite task state management", "fileread"]
timestamp: 2026-10-02T05:44:25.935645+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

Read a section of kanban_db_dispatch.py containing three core dispatch functions: default assignee application, reclaim phase for stale/crashed tasks, and spawn budget calculation for concurrency control. The code manages SQLite-backed kanban task state with event logging and worker lifecycle management.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- _apply_default_assignee persists kanban.default_assignee on unassigned ready rows, appends an "assigned" event, returns False on write failure
- _run_reclaim_phase reclaims stale/orphaned/crashed/timed-out running tasks, detects crashed workers, enforces max runtime, and recomputes ready tasks
- _tick_spawn_budget computes (may_spawn, spawn_budget) using max_spawn (per-board concurrency cap) and max_in_progress (host-level cap across boards)
- Concurrency logic counts running tasks to prevent per-tick budget from growing concurrency N every tick

## Concepts
- kanban task dispatch
- default assignee
- reclaim phase
- spawn budget concurrency control
- SQLite task state management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
