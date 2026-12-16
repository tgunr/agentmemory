---
type: discovery
title: Skill Discovery: kanban-worker
description: Detailed documentation for Hermes Kanban worker lifecycle and behavior
resource: agentmemory://observation/obs_mxoq2tn0_adcd7f11593e
tags: ["Kanban lifecycle", "tenant isolation", "git worktree", "multi-agent collaboration", "Hermes Kanban", "discovery"]
timestamp: 2026-12-15T13:13:37.164327+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'kanban-worker' skill documentation to understand its operational constraints. This provides critical information on workspace handling, tenant isolation, and how to correctly signal task completion or request human review within the Hermes Kanban framework.

## Facts
- The Kanban lifecycle (orient, work, heartbeat, block/complete) is auto-injected via KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace kinds: 'scratch' (temp), 'dir:<path>' (shared persistent), and 'worktree' (git worktree)
- Tenant isolation is managed via the $HERMES_TENANT environment variable; memory entries must be prefixed to prevent leakage
- Handoffs use kanban_complete with structured summary and metadata
- Human reviews are triggered by blocking with 'review-required: ' prefix in the reason

## Concepts
- Kanban lifecycle
- tenant isolation
- git worktree
- multi-agent collaboration
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 7 · Confidence: 1_
