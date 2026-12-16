---
type: discovery
title: View kanban-worker skill details
description: Inspecting Hermes Kanban worker guidelines and workspace protocols
resource: agentmemory://observation/obs_mxov72wm_bc17eb23cd9f
tags: ["Hermes Kanban workflow", "Multi-agent collaboration", "Tenant isolation", "Git worktree", "kanban-worker", "discovery"]
timestamp: 2026-12-15T15:36:53.878781+00:00
source: agentmemory
session_id: local-cc0885e5c16604a281187591998e0b78269f3318882e3b969c673569e033dce2
importance: 6
confidence: 1
---
# Summary

The agent retrieved the 'kanban-worker' skill documentation to understand how to operate within the Hermes Kanban framework. This includes workspace management, tenant isolation protocols, and the correct way to signal completion or request human review.

## Facts
- Kanban lifecycle (orient, work, heartbeat, block/complete) is auto-injected via KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace kinds: 'scratch' (temporary), 'dir:<path>' (shared persistent), and 'worktree' (Git worktree)
- Tenant isolation requires prefixing persistent memory entries with $HERMES_TENANT
- The 'kanban_complete' tool requires a summary and structured metadata for downstream consumption
- Code tasks requiring review should use 'kanban_block' with reason prefixed 'review-required:'

## Concepts
- Hermes Kanban workflow
- Multi-agent collaboration
- Tenant isolation
- Git worktree
- kanban-worker

## Files
- `agent/prompt_builder.py`

_Importance: 6 · Confidence: 1_
