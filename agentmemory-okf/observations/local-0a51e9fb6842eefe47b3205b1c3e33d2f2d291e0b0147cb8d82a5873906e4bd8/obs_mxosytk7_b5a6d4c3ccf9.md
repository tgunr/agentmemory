---
type: Search
title: Search for iteration and turn limits
description: Investigating max_iterations and max_turns implementation across the codebase
resource: agentmemory://observation/obs_mxosytk7_b5a6d4c3ccf9
tags: ["iteration budget", "agent lifecycle", "max_turns", "max_iterations", "delegation policy", "search"]
timestamp: 2026-12-15T14:34:29.287431+00:00
source: agentmemory
session_id: local-0a51e9fb6842eefe47b3205b1c3e33d2f2d291e0b0147cb8d82a5873906e4bd8
importance: 6
confidence: 1
---
# Summary

The user searched for all occurrences of 'max_iterations' and 'max_turns' to understand how the agent limits its execution loop. The results reveal a hierarchical structure where 'max_turns' (from config or CLI) and 'max_iterations' (for subagents/delegation) control the iteration budget.

## Facts
- config.yaml defines max_turns at lines 18 (100) and 312 (20)
- agent/subagents/config.py notes delegation.max_iterations is parsed like agent.max_turns
- agent/legacy_cli.py defaults max_turns to 10
- agent/iteration_budget.py defines the relationship between agent.max_turns and delegation.max_iterations
- agent/relay_runtime.py uses config["max_turns"] to cap execution

## Concepts
- iteration budget
- agent lifecycle
- max_turns
- max_iterations
- delegation policy

## Files
- `agent/subagents/continuation.py`
- `agent/subagents/spawn.py`
- `agent/subagent_lifecycle.py`
- `agent/managed_worker.py`
- `agent/iteration_budget.py`
- `agent/relay_runtime.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
