---
type: discovery
title: Skill discovery: kanban-worker
description: Detailed documentation for Hermes Kanban worker behavior and lifecycle
resource: agentmemory://observation/obs_mxormjro_12f9cbc5e35a
tags: ["Hermes Kanban workflow", "multi-agent collaboration", "tenant isolation", "workspace management", "kanban-worker", "discovery"]
timestamp: 2026-12-15T13:56:57.108294+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'kanban-worker' skill documentation. This provides critical implementation details for how agents should manage workspaces, handle tenant isolation, and perform handoffs using specific tool call patterns.

## Facts
- Kanban lifecycle (orient, work, heartbeat, block/complete) is auto-injected as KANBAN_GUIDANCE via agent/prompt_builder.py
- Workspace kinds: 'scratch' (temporary), 'dir:<path>' (shared/persistent), and 'worktree' (Git worktree)
- Tenant isolation requires prefixing memory entries with $HERMES_TENANT to prevent leaks
- Worker completion uses kanban_complete(summary, metadata) for downstream handoffs
- For human review, use kanban_block with reason prefixed 'review-required: '

## Concepts
- Hermes Kanban workflow
- multi-agent collaboration
- tenant isolation
- workspace management
- kanban-worker

## Files
- `agent/prompt_builder.py`

_Importance: 7 · Confidence: 1_
