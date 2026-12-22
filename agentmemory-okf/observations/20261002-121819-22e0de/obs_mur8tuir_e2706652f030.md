---
type: CommandRun
title: Search for max_turns references in Hermes agent Python codebase
description: Recursive grep for "max_turns" across /Users/davec/.hermes/hermes-agent, limited to Python files
resource: agentmemory://observation/obs_mur8tuir_e2706652f030
tags: ["max_turns", "agent iteration cap", "config normalization migration", "GoalManager", "batch runner max_iterations", "kanban goal_max_turns", "commandrun"]
timestamp: 2026-10-02T17:34:56.448695+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 4
confidence: 1
---
# Summary

A grep was run to map where max_turns is defined, normalized, and consumed in the Hermes agent codebase. The results show a single iteration cap flowing from config and goals into batch_runner's max_iterations, plus several kanban and eval-specific usages. This matters for understanding agent loop limits and the recent config migration of the legacy root-level key.

## Facts
- batch_runner.py:873 defines max_turns: int = 10 (default), and line 992 passes it as max_iterations=max_turns, capping tool-calling iterations per prompt.
- hermes_cli/config.py:1863-1878 implements _normalize_max_turns_config, moving a legacy root-level max_turns into the agent section; the schema default is injected only when the user set max_turns somewhere.
- hermes_cli/config.py:1892 contains _normalize_max_turns_config logic converting raw agent.max_turns into an integer iteration cap that is at least 1.
- hermes_cli/config.py:2394-2399 also migrates a root-level max_turns key into agent_user_config, and line 3003-3011 reads agent.max_turns for display and compares it against a GHOST environment variable.
- hermes_cli/goals.py:424 declares max_turns: int = DEFAULT_MAX_TURNS and line 466 restores it from stored data; evals/goal_command_parity.py:22 constructs GoalManager with default_max_turns=17.
- kanban tooling exposes goal_max_turns: tools/kanban_tools_schemas.py:484 defines the property, tools/kanban_tools.py:1084 passes goal_max_turns through, and hermes_cli/kanban_db_connect.py:832 declares a goal_max_turns SQLite column.
- hermes_cli/setup_quick.py:197 sets agent.max_turns to 90 during quick setup.
- Eval harnesses use small values: evals/desktop_bug_campaign/hooks_live.py:73 sets agent.max_turns=3, and evals/desktop_bug_campaign/persistence_live.py:61 sets agent.max_turns=1 with compression disabled.

## Concepts
- max_turns
- agent iteration cap
- config normalization migration
- GoalManager
- batch runner max_iterations
- kanban goal_max_turns

## Files
- `/Users/davec/.hermes/hermes-agent/batch_runner.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/goals.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_connect.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/setup_quick.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools_schemas.py`
- `/Users/davec/.hermes/hermes-agent/evals/goal_command_parity.py`
- `/Users/davec/.hermes/hermes-agent/evals/desktop_bug_campaign/hooks_live.py`
- `/Users/davec/.hermes/hermes-agent/evals/desktop_bug_campaign/persistence_live.py`

_Importance: 4 · Confidence: 1_
