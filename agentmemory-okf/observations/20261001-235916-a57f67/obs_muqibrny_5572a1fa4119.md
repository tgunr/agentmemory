---
type: Search
title: Search for max_turns/max_runtime patterns in kanban_tools.py
description: Regex search of kanban task tool definitions for turn/runtime limit parameters
resource: agentmemory://observation/obs_muqibrny_5572a1fa4119
tags: ["kanban task creation", "max_turns / goal_max_turns", "max_runtime_seconds", "goal mode", "completion_contract", "idempotency_key", "tool argument parsing", "search"]
timestamp: 2026-10-02T05:13:02.924795+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Search located where turn and runtime caps are wired into kanban task creation, around lines 1079-1087 of kanban_tools.py. The task-creation call accepts goal_max_turns and max_runtime_seconds (both coerced with _opt_int) alongside overrides, goal mode, and a completion contract. This clarifies the parameter surface for task runtime/turn budgeting.

## Facts
- Search pattern: max_turns|max_runtime|MAX_TURNS with context 3, limit 30, output_mode content
- File searched: /Users/davec/.hermes/hermes-agent/tools/kanban_tools.py
- 9 total matches found; output shown covers lines 1079-1087
- Matches are arguments to a task-spawning call: project_source_task_id, triage, creator_task_id=self_tid, idempotency_key, max_runtime_seconds, skills, model_override, provider_override, goal_mode, goal_max_turns, completion_contract, initial_status (default "running"), created_by, session_id
- Numeric params parsed via _opt_int: max_runtime_seconds and goal_max_turns from args
- Identity/self-reference via _persisted_identity() and self_tid

## Concepts
- kanban task creation
- max_turns / goal_max_turns
- max_runtime_seconds
- goal mode
- completion_contract
- idempotency_key
- tool argument parsing

## Files
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`

_Importance: 4 · Confidence: 1_
