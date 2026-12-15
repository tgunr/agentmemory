---
type: discovery
title: View kanban-worker skill details
description: Inspecting documentation for Hermes Kanban worker protocols
resource: agentmemory://observation/obs_mupvxr54_73038db7bcc7
tags: ["Kanban lifecycle", "tenant isolation", "workspace management", "multi-agent collaboration", "Hermes Kanban", "discovery"]
timestamp: 2026-10-01T18:46:17.511200+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'kanban-worker' skill documentation to understand the operational protocols for Hermes Kanban workers. This includes workspace management, tenant isolation rules, and proper handoff patterns using kanban_complete and kanban_block.

## Facts
- Kanban workers receive an auto-injected KANBAN_GUIDANCE lifecycle prompt from agent/prompt_builder.py
- Workspace kinds include 'scratch' (tmp), 'dir:<path>' (persistent), and 'worktree' (Git worktree)
- Tenant isolation via $HERMES_TENANT requires prefixing memory entries to prevent context leaks
- The 'kanban_complete' tool should use structured summary and metadata for downstream workers
- Tasks requiring human review should use 'kanban_block' with a 'review-required: ' prefix in the reason

## Concepts
- Kanban lifecycle
- tenant isolation
- workspace management
- multi-agent collaboration
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
