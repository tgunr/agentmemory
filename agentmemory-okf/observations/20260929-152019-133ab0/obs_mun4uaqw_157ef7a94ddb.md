---
type: discovery
title: Skill Discovery: kanban-orchestrator
description: Reviewing the decomposition playbook for orchestrator profiles
resource: agentmemory://observation/obs_mun4uaqw_157ef7a94ddb
tags: ["kanban orchestration", "multi-agent routing", "task decomposition", "profile discovery", "human-in-the-loop", "discovery"]
timestamp: 2026-09-29T20:32:14.306667+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 7
confidence: 1
---
# Summary

The user retrieved the documentation for the 'kanban-orchestrator' skill. This skill provides the strategic playbook for decomposing work into Kanban tasks and emphasizes the importance of profile discovery to avoid assignment failures.

## Facts
- The orchestrator's primary role is routing, not execution ("decompose, don't execute").
- Orchestrators must discover available profiles using `hermes profile list` or `kanban_list` before planning tasks.
- Assigning tasks to unknown profiles results in silent failure (tasks stay in 'ready' state).
- Kanban tasks should be used for multi-specialist work, crash resilience, human-in-the-loop, parallelization, or when an audit trail is required.
- Small, one-shot reasoning tasks should use `delegate_task` instead of the Kanban board.

## Concepts
- kanban orchestration
- multi-agent routing
- task decomposition
- profile discovery
- human-in-the-loop

## Files
- `kanban-orchestrator`

_Importance: 7 · Confidence: 1_
