---
type: discovery
title: Found memory pressure dispatch functions in kanban_db_dispatch.py
description: grep search in ~/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
resource: agentmemory://observation/obs_mxud38ok_cd2a75e2010d
tags: ["memory pressure classification", "dispatch_once", "kanban task counting", "gateway.memory_status.classify_pressure", "discovery"]
timestamp: 2026-12-19T11:56:38.708440+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A terminal grep search located key dispatch-related functions in hermes_cli/kanban_db_dispatch.py, including _memory_pressure_level, count_running_tasks, and count_running_tasks_other_boards. The memory pressure function wraps gateway.memory_status.classify_pressure and defaults to "unknown" on failure, ensuring dispatch is never blocked on systems without /proc. It is invoked inside dispatch_once at line 2062.

## Facts
- _memory_pressure_level defined at line 1789 in hermes_cli/kanban_db_dispatch.py
- count_running_tasks defined at line 1735; count_running_tasks_other_boards at line 1752
- _memory_pressure_level classifies system memory pressure as ok/elevated/critical/unknown
- Reuses gateway.memory_status.classify_pressure for consistency with dashboard banner and OOM heuristics
- Returns "unknown" on non-Linux or read failure to avoid bricking dispatch where /proc is unavailable
- Called at line 2062 within dispatch_once function

## Concepts
- memory pressure classification
- dispatch_once
- kanban task counting
- gateway.memory_status.classify_pressure

## Files
- `hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
