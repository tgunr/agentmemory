---
type: Search
title: Search for max_runtime_seconds across Python files
description: Searched /Users/davec/.hermes/hermes-agent for pattern max_runtime_seconds, 210 total matches, results truncated
resource: agentmemory://observation/obs_muqic0za_52c1f26213b4
tags: ["max_runtime_seconds", "task runtime cap", "SIGTERM worker re-queue timed_out", "kanban tools schema", "search"]
timestamp: 2026-10-02T05:13:14.996120+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 5
confidence: 1
---
# Summary

A file search for "max_runtime_seconds" located its usage in kanban_tools.py where it is parsed via _opt_int and passed during task creation, its schema definition in kanban_tools_schemas.py describing it as a per-task runtime cap with SIGTERM and re-queue behavior, and a reference in plugin_api.py. The search returned 210 total matches but was truncated at 25, indicating widespread usage across the codebase.

## Facts
- Pattern "max_runtime_seconds" found in 3 files: kanban_tools.py, kanban_tools_schemas.py, plugin_api.py
- kanban_tools.py line 1082: max_runtime_seconds=_opt_int(args.get("max_runtime_seconds")) passed to task creation
- kanban_tools_schemas.py lines 441-445: defined as integer property, per-task runtime cap; dispatcher SIGTERMs worker and re-queues task with outcome='timed_out' when exceeded
- plugin_api.py lines 408-410: references workspace_kind, workspace_path, parents fields in same context area
- Total count 210, results truncated at 25 matches; hint suggests using offset=25 or narrowing pattern

## Concepts
- max_runtime_seconds
- task runtime cap
- SIGTERM worker re-queue timed_out
- kanban tools schema

## Files
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools_schemas.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`

_Importance: 5 · Confidence: 1_
