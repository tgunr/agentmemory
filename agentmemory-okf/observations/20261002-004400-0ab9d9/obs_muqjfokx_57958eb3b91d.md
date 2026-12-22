---
type: discovery
title: Kanban multi-agent skill metadata and content retrieved
description: skill_view(name='kanban') returned SKILL.md and linked references
resource: agentmemory://observation/obs_muqjfokx_57958eb3b91d
tags: ["Kanban multi-agent workflow", "orchestrator decomposition", "worker pitfalls", "task graph routing", "skill_view", "discovery"]
timestamp: 2026-10-02T05:44:05.168278+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 4
confidence: 1
---
# Summary

The kanban skill was viewed via skill_view, revealing a multi-agent orchestration playbook. It defines an orchestrator-worker pattern where goals are decomposed into task graphs routed to specialist profiles, with workers executing tasks and reporting structured handoffs. The skill includes detailed references for both orchestrator decomposition and worker pitfalls, and is ready for immediate use with no setup required.

## Facts
- Skill name: kanban, version 1.0.0, author Hermes Agent, license MIT
- Skill path: /Users/davec/.hermes/skills/rare/kanban/SKILL.md
- Tags: kanban, multi-agent, orchestration, workflow, routing
- Readiness status: available, no setup needed
- Two roles defined: Orchestrator (decomposition, routing, dependency management) and Worker (task execution, structured handoffs, blocking when stuck)
- Linked references: kanban-orchestrator.md, kanban-worker.md, subagent-driven-development.md
- Orchestrator playbook covers fan-out/fan-in, parallel lanes, dependency gates, profile discovery, anti-temptation rules
- Worker pitfalls cover workspace kinds, handoff shapes, retry diagnostics, heartbeat conventions, stuck worker recovery

## Concepts
- Kanban multi-agent workflow
- orchestrator decomposition
- worker pitfalls
- task graph routing
- skill_view

## Files
- `/Users/davec/.hermes/skills/rare/kanban/SKILL.md`

_Importance: 4 · Confidence: 1_
