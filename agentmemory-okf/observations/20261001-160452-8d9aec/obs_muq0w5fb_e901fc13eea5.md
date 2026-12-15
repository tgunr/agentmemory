---
type: discovery
title: Skill Discovery: Kanban Multi-Agent Workflow
description: Viewed details for the 'kanban' orchestration skill
resource: agentmemory://observation/obs_muq0w5fb_e901fc13eea5
tags: ["multi-agent orchestration", "task decomposition", "fan-out/fan-in patterns", "agent handoffs", "kanban", "discovery"]
timestamp: 2026-10-01T21:05:00.788961+00:00
source: agentmemory
session_id: 20261001_160452_8d9aec
importance: 7
confidence: 1
---
# Summary

The agent discovered the 'kanban' skill, which provides a framework for multi-agent orchestration. This includes detailed methodologies for decomposing complex tasks into agent-specific workflows and managing worker lifecycle issues like retries and stuck processes.

## Facts
- The skill defines a multi-agent workflow with two primary roles: Orchestrator and Worker.
- Orchestrator focuses on goal decomposition, task graph sketching, and profile discovery.
- Worker focuses on task execution, workspace handling (scratch, dir, worktree), and structured handoffs.
- The skill includes specific playbooks for orchestrator patterns and worker pitfall mitigation.

## Concepts
- multi-agent orchestration
- task decomposition
- fan-out/fan-in patterns
- agent handoffs
- kanban

## Files
- `rare/kanban/SKILL.md`
- `rare/kanban/references/kanban-orchestrator.md`
- `rare/kanban/references/kanban-worker.md`
- `rare/kanban/references/subagent-driven-development.md`

_Importance: 7 · Confidence: 1_
