---
type: Search
title: Found _default_spawn function definition
description: Searched for spawn function definition in kanban_db_dispatch.py
resource: agentmemory://observation/obs_muqjgfje_d74b533b6b14
tags: ["task spawning", "kanban dispatch", "function definition", "search"]
timestamp: 2026-10-02T05:44:40.103923+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A search was performed to locate the _default_spawn function definition within kanban_db_dispatch.py. The function was found at line 2870 with a signature accepting a Task object, workspace string, optional board parameter, and returning an Optional[int]. This appears to be a default task spawning implementation in the Hermes CLI kanban dispatch system.

## Facts
- Tool used: search_files
- Pattern searched: def _default_spawn
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- Match found at line 2870
- Function signature: def _default_spawn(task: Task, workspace: str, *, board: Optional[str] = None) -> Optional[int]
- Total matches: 1

## Concepts
- task spawning
- kanban dispatch
- function definition

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
