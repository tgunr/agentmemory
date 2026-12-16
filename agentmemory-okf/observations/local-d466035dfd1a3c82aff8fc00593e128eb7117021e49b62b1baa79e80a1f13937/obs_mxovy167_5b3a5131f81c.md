---
type: discovery
title: Skill Discovery: kanban-worker
description: Detailed documentation for Hermes Kanban worker lifecycle and behaviors
resource: agentmemory://observation/obs_mxovy167_5b3a5131f81c
tags: ["Kanban lifecycle", "multi-agent workflow", "tenant isolation", "Git worktree", "Hermes Kanban", "discovery"]
timestamp: 2026-12-15T15:57:51.343477+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 6
confidence: 1
---
# Summary

The user retrieved the 'kanban-worker' skill documentation to understand the operational requirements for Hermes Kanban workers. This includes workspace management, tenant isolation protocols, and the structured way to report completion or request human review.

## Facts
- The KANBAN_GUIDANCE lifecycle (orient, work, heartbeat, block/complete) is auto-injected into worker system prompts via agent/prompt_builder.py
- Workspace types include 'scratch' (temporary), 'dir:<path>' (persistent shared), and 'worktree' (Git worktree)
- Tenant isolation via $HERMES_TENANT requires prefixing memory entries to prevent leakage
- Handoffs use kanban_complete(summary, metadata) or kanban_block(reason) for state transitions
- Human review is triggered by prefixing a block reason with 'review-required: '

## Concepts
- Kanban lifecycle
- multi-agent workflow
- tenant isolation
- Git worktree
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 6 · Confidence: 1_
