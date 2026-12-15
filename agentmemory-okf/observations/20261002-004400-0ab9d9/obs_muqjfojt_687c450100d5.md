---
type: discovery
title: Skill Inspection: kanban-worker
description: Detailed documentation for Hermes Kanban worker behaviors
resource: agentmemory://observation/obs_muqjfojt_687c450100d5
tags: ["Hermes Kanban workflow", "multi-agent collaboration", "tenant isolation", "Git worktree", "task lifecycle", "discovery"]
timestamp: 2026-10-02T05:44:05.126551+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

The user retrieved the documentation for the 'kanban-worker' skill. This skill provides technical guidance on workspace management, tenant isolation, and structured handoff patterns (completing or blocking tasks) within the Hermes Kanban multi-agent workflow.

## Facts
- The `KANBAN_GUIDANCE` lifecycle (orient, work, heartbeat, block/complete) is auto-injected into worker system prompts via `agent/prompt_builder.py`.
- Workspace types include `scratch` (temporary), `dir:<path>` (shared persistent), and `worktree` (Git-based).
- Tenant isolation requires prefixing persistent memory entries with `$HERMES_TENANT` to prevent context leakage.
- Handoffs use `kanban_complete` with structured metadata or `kanban_block` with a `review-required: ` prefix for human intervention.

## Concepts
- Hermes Kanban workflow
- multi-agent collaboration
- tenant isolation
- Git worktree
- task lifecycle

## Files
- `agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
