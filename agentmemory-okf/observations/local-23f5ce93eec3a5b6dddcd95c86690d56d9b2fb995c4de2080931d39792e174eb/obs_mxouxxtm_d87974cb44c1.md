---
type: discovery
title: Skill Discovery: kanban-worker
description: Detailed guidance for Hermes Kanban worker agents
resource: agentmemory://observation/obs_mxouxxtm_d87974cb44c1
tags: ["Kanban lifecycle", "multi-agent collaboration", "tenant isolation", "Git worktree", "Hermes Kanban", "discovery"]
timestamp: 2026-12-15T15:29:47.386084+00:00
source: agentmemory
session_id: local-23f5ce93eec3a5b6dddcd95c86690d56d9b2fb995c4de2080931d39792e174eb
importance: 7
confidence: 1
---
# Summary

The user retrieved the documentation for the 'kanban-worker' skill. This provides critical operational guidelines for agents operating within the Hermes Kanban framework, including workspace management, tenant isolation, and proper handoff protocols.

## Facts
- The Kanban lifecycle (orient → work → heartbeat → block/complete) is auto-injected as KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace kinds include 'scratch' (ephemeral), 'dir:<path>' (shared persistent), and 'worktree' (Git worktree)
- Tenant isolation requires prefixing persistent memory entries with $HERMES_TENANT to prevent context leakage
- Downstream workers consume results via kanban_complete(summary, metadata)
- Tasks requiring human review should use kanban_block with a 'review-required: ' reason prefix

## Concepts
- Kanban lifecycle
- multi-agent collaboration
- tenant isolation
- Git worktree
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 7 · Confidence: 1_
