---
type: FileRead
title: Read prompt_builder.py guidance constants
description: Inspecting SKILLS_GUIDANCE and KANBAN_GUIDANCE
resource: agentmemory://observation/obs_mto5oyvd_0bd9777cfb30
tags: ["context compression", "skill management", "Kanban task protocol", "task heartbeat", "skill_manage", "kanban_heartbeat", "fileread"]
timestamp: 2026-09-05T09:04:09.091856+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 5
confidence: 1
---
# Summary

The user read a section of the prompt builder to understand the operational guidance provided to the agent. This includes how to handle pruned skills and the mandatory heartbeat protocol for Kanban tasks to prevent task reclamation.

## Facts
- SKILLS_GUIDANCE contains a safety rule regarding `[SKILL_PRUNED]` markers used during context compression.
- KANBAN_GUIDANCE defines the protocol for task execution using a SQLite DB at `~/.hermes/kanban.db`.
- The agent must use `kanban_heartbeat` at least once an hour for tasks expected to run long to avoid being reclaimed by the dispatcher.
- Specific instructions exist to reload pruned skills with `skill_view` before acting on them.

## Concepts
- context compression
- skill management
- Kanban task protocol
- task heartbeat
- skill_manage
- kanban_heartbeat

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
