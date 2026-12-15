---
type: discovery
title: Skill Discovery: kanban-orchestrator
description: Decomposition playbook for multi-agent orchestration
resource: agentmemory://observation/obs_muq0w5fe_9ac30dad9b4e
tags: ["multi-agent orchestration", "kanban workflow", "task decomposition", "agent profiling", "human-in-the-loop", "discovery"]
timestamp: 2026-10-01T21:05:00.788893+00:00
source: agentmemory
session_id: 20261001_160452_8d9aec
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'kanban-orchestrator' skill definition, which outlines how to manage multi-agent workflows. It emphasizes profile discovery to avoid assignment failures and strictly prohibits the orchestrator from performing implementation tasks.

## Facts
- The kanban-orchestrator skill provides a playbook for decomposing work and routing it through Kanban.
- Orchestrators must discover available profiles using `hermes profile list` or `kanban_list` before planning tasks.
- A core rule is "decompose, don't execute": orchestrators should not perform implementation work themselves.
- The dispatcher fails silently if a task is assigned to an unknown profile.
- Kanban tasks are preferred for tasks requiring multiple specialists, durability, human-in-the-loop, parallelism, or audit trails.

## Concepts
- multi-agent orchestration
- kanban workflow
- task decomposition
- agent profiling
- human-in-the-loop

## Files
- `kanban-orchestrator`

_Importance: 7 · Confidence: 1_
