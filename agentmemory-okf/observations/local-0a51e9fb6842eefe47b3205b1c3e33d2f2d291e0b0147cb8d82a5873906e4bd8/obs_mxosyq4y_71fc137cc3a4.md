---
type: Search
title: Search for max_iterations implementation
description: Grep results for iteration limit configuration and usage
resource: agentmemory://observation/obs_mxosyq4y_71fc137cc3a4
tags: ["iteration budget", "agent lifecycle", "subagent delegation", "max_iterations", "search"]
timestamp: 2026-12-15T14:34:24.850316+00:00
source: agentmemory
session_id: local-0a51e9fb6842eefe47b3205b1c3e33d2f2d291e0b0147cb8d82a5873906e4bd8
importance: 5
confidence: 1
---
# Summary

The agent performed a codebase-wide grep to identify how the max_iterations parameter is defined, passed to subagents, and used to determine exit reasons. This helps understand the mechanism for controlling agent execution budget and handling exhaustion.

## Facts
- max_iterations is used to define agent.iteration_budget in agent/turn_context.py
- agent/subagents/config.py contains _get_max_iterations() which resolves turn limits from config
- agent/subagents/child_run.py handles exit_reason logic (completed vs max_iterations)
- The term is used across agent/turn_loop_errors.py, agent/turn_truncation.py, and agent/subagents/spawn.py

## Concepts
- iteration budget
- agent lifecycle
- subagent delegation
- max_iterations

## Files
- `agent/turn_context.py`
- `agent/turn_loop_errors.py`
- `agent/turn_truncation.py`
- `agent/subagents/config.py`
- `agent/subagents/child_run.py`
- `agent/subagents/spawn.py`

_Importance: 5 · Confidence: 1_
