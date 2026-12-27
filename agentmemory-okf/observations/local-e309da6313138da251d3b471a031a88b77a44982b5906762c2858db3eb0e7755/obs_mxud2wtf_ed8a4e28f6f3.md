---
type: FileRead
title: Inspect kanban dispatch ready/review spawn budget logic
description: Lines 2200-2320 of hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mxud2wtf_ed8a4e28f6f3
tags: ["kanban dispatch", "spawn budget", "review lane", "fileread"]
timestamp: 2026-12-19T11:56:23.331891+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

The inspected section shows shared spawn-capacity handling between ready and review lanes: ready tasks are capped one below the budget when a review agent can spawn, while review tasks may consume the full budget. This preserves capacity for review work without granting extra spawns.

## Facts
- File inspected: ~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- When spawn_budget is positive and a review task is spawnable, ready lane gets ready_budget = max(spawn_budget - 1, 0)
- Ready tasks stop spawning once spawned reaches ready_budget
- Review tasks use the full shared spawn_budget and stop when spawned reaches spawn_budget
- Review rows without an assignee are appended to result.skipped_unassigned

## Concepts
- kanban dispatch
- spawn budget
- review lane

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 4 · Confidence: 1_
