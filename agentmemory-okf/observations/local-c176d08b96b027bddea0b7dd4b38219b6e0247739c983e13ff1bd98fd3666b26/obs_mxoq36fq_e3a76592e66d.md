---
type: discovery
title: Retrieve kanban-orchestrator skill playbook
description: Loading orchestration rules and decomposition patterns
resource: agentmemory://observation/obs_mxoq36fq_e3a76592e66d
tags: ["kanban orchestration", "task decomposition", "multi-agent routing", "profile discovery", "anti-temptation rules", "discovery"]
timestamp: 2026-12-15T13:13:53.750238+00:00
source: agentmemory
session_id: local-c176d08b96b027bddea0b7dd4b38219b6e0247739c983e13ff1bd98fd3666b26
importance: 7
confidence: 1
---
# Summary

The agent retrieved the detailed playbook for the kanban-orchestrator skill. This defines the strict boundaries of the orchestrator role, emphasizing task decomposition and routing over direct execution, and provides critical instructions on profile discovery to prevent assignment errors.

## Facts
- The kanban-orchestrator skill is a decomposition playbook for routing work via Kanban.
- Core principle: "route, don't execute" (don't do the work yourself).
- Orchestrators must discover available profiles using `hermes profile list` or `kanban_list` before assignment.
- Assigning tasks to non-existent profiles results in silent failure (tasks stuck in 'ready').
- Kanban boards are preferred for multi-specialist tasks, persistence, parallelization, or human-in-the-loop requirements.

## Concepts
- kanban orchestration
- task decomposition
- multi-agent routing
- profile discovery
- anti-temptation rules

## Files
- `kanban-orchestrator`

_Importance: 7 · Confidence: 1_
