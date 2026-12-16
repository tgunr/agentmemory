---
type: discovery
title: Skill Discovery: kanban-worker
description: Detailed guidance on Hermes Kanban worker lifecycle and workspace handling
resource: agentmemory://observation/obs_mxop303k_33eb692be153
tags: ["Kanban lifecycle", "Tenant isolation", "Git worktree", "Hermes Kanban", "multi-agent collaboration", "discovery"]
timestamp: 2026-12-15T12:45:45.920685+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 7
confidence: 1
---
# Summary

The user retrieved the 'kanban-worker' skill documentation to understand how to operate within the Hermes Kanban framework. This provides critical instructions on workspace management, tenant isolation, and the correct way to hand off completed or blocked tasks.

## Facts
- The Kanban lifecycle (orient → work → heartbeat → block/complete) is auto-injected via KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace types: 'scratch' (temporary), 'dir:<path>' (shared persistent), and 'worktree' (Git worktree)
- Tenant isolation is required via $HERMES_TENANT prefixing for persistent memory entries
- The 'kanban_complete' tool requires a summary and metadata (e.g., changed_files, decisions)
- Tasks requiring human review should use 'kanban_block' with a reason prefixed 'review-required:'

## Concepts
- Kanban lifecycle
- Tenant isolation
- Git worktree
- Hermes Kanban
- multi-agent collaboration

## Files
- `agent/prompt_builder.py`

_Importance: 7 · Confidence: 1_
