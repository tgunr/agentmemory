---
type: discovery
title: Skill View: kanban-orchestrator
description: Decomposition playbook for orchestrator profiles
resource: agentmemory://observation/obs_mur8zy3k_90cc829462f0
tags: ["kanban orchestration", "multi-agent routing", "task decomposition", "profile discovery", "fan-out pattern", "discovery"]
timestamp: 2026-10-02T17:39:41.019495+00:00
source: agentmemory
session_id: 20261002_121819_22e0de
importance: 7
confidence: 1
---
# Summary

Retrieved the detailed documentation for the 'kanban-orchestrator' skill. This provides the operational guidelines for how an orchestrator agent should decompose tasks, discover available worker profiles, and adhere to the "route, don't execute" principle.

## Facts
- The orchestrator's core responsibility is routing via Kanban rather than direct execution.
- Orchestrators must discover available profiles using `hermes profile list` or `kanban_list` before decomposition.
- Assigning tasks to unknown profiles results in silent failure (cards stay in 'ready' state).
- The "don't do the work yourself" rule is a fundamental constraint for this profile.
- Kanban is preferred for multi-specialist needs, persistence, parallelization, or human-in-the-loop requirements.

## Concepts
- kanban orchestration
- multi-agent routing
- task decomposition
- profile discovery
- fan-out pattern

## Files
- `kanban-orchestrator`

_Importance: 7 · Confidence: 1_
