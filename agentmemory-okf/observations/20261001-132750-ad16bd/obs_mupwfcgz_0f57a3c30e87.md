---
type: discovery
title: Kanban Orchestrator skill definition viewed
description: skill_view for kanban-orchestrator v3.0.0
resource: agentmemory://observation/obs_mupwfcgz_0f57a3c30e87
tags: ["kanban orchestration", "multi-agent routing", "anti-temptation rules", "profile discovery", "kanban-worker", "discovery"]
timestamp: 2026-10-01T18:59:58.298545+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The user viewed the kanban-orchestrator skill definition, which details the decomposition playbook and anti-temptation rules for routing work through Kanban. The skill emphasizes that the orchestrator must discover available profiles before planning, never execute work itself, and create Kanban tasks when specific conditions are met rather than doing one-shot work directly.

## Facts
- Skill name: kanban-orchestrator, version 3.0.0, tags: kanban, multi-agent, orchestration, routing
- Related skill: kanban-worker; core lifecycle auto-injected via KANBAN_GUIDANCE system-prompt block
- Core rule: "route, don't execute" — orchestrator must not do implementation work itself
- No default specialist roster exists; profiles are user-configured and must be discovered before fan-out
- Profile discovery methods: hermes profile list, kanban_list(assignee=...), or asking the user
- Six conditions trigger Kanban board creation: multiple specialists, crash survivability, human-in-the-loop, parallel subtasks, review/iteration, audit trail
- Kanban board rows persist in SQLite forever; unknown assignee names cause silent dispatcher failure

## Concepts
- kanban orchestration
- multi-agent routing
- anti-temptation rules
- profile discovery
- kanban-worker

_Importance: 4 · Confidence: 1_
