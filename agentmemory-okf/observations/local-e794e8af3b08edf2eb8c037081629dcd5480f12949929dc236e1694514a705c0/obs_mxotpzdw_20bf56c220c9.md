---
type: discovery
title: Retrieve kanban-orchestrator skill playbook
description: Accessing decomposition rules and orchestration guidelines
resource: agentmemory://observation/obs_mxotpzdw_20bf56c220c9
tags: ["kanban orchestration", "multi-agent routing", "task decomposition", "profile discovery", "anti-temptation rules", "discovery"]
timestamp: 2026-12-15T14:55:36.548975+00:00
source: agentmemory
session_id: local-e794e8af3b08edf2eb8c037081629dcd5480f12949929dc236e1694514a705c0
importance: 7
confidence: 1
---
# Summary

The system retrieved the 'kanban-orchestrator' skill content, which outlines the decomposition playbook for multi-agent orchestration. It emphasizes the importance of discovering existing profiles before task assignment to prevent silent failures in the routing process.

## Facts
- The 'kanban-orchestrator' skill provides a deeper playbook for profiles routing work via Kanban.
- Orchestrators must discover available profiles using 'hermes profile list' or 'kanban_list' before task decomposition.
- Assigning a task to an unknown profile results in the task staying in 'ready' status indefinitely without error.
- Core lifecycle and the "decompose, don't execute" rule are auto-injected via KANBAN_GUIDANCE.
- Kanban should be used for multi-specialist tasks, long-running work, parallelizable tasks, or when an audit trail is required.

## Concepts
- kanban orchestration
- multi-agent routing
- task decomposition
- profile discovery
- anti-temptation rules

## Files
- `kanban-orchestrator`

_Importance: 7 · Confidence: 1_
