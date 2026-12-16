---
type: discovery
title: Discovered kanban-worker skill documentation
description: Detailed guidance for Hermes Kanban worker lifecycle and workspace handling
resource: agentmemory://observation/obs_mxox8tiq_4d7de8775ea9
tags: ["Kanban lifecycle", "tenant isolation", "git worktree", "multi-agent orchestration", "Hermes Kanban", "discovery"]
timestamp: 2026-12-15T16:34:14.258828+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The user retrieved the 'kanban-worker' skill documentation to understand the operational protocols for Hermes Kanban workers. This includes workspace management, tenant isolation requirements, and the correct way to hand off tasks using completion or blocking signals.

## Facts
- The Kanban lifecycle (orient, work, heartbeat, block/complete) is auto-injected via KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace types: 'scratch' (temp), 'dir:<path>' (shared persistent), and 'worktree' (git worktree)
- Tenant isolation requires prefixing memory entries with $HERMES_TENANT to prevent context leakage
- To signal human review, workers should use 'kanban_block' with 'reason' prefixed 'review-required: '
- The 'kanban_complete' tool expects structured summary and metadata (e.g., changed_files, tests_run)

## Concepts
- Kanban lifecycle
- tenant isolation
- git worktree
- multi-agent orchestration
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 6 · Confidence: 1_
