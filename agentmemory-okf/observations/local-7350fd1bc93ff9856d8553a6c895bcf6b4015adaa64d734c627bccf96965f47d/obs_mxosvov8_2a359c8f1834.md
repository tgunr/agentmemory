---
type: discovery
title: Discovered kanban-worker skill details
description: Exploring Hermes Kanban worker lifecycle and workspace protocols
resource: agentmemory://observation/obs_mxosvov8_2a359c8f1834
tags: ["Kanban lifecycle", "Tenant isolation", "Git worktree", "Multi-agent orchestration", "Hermes Kanban", "discovery"]
timestamp: 2026-12-15T14:32:03.236175+00:00
source: agentmemory
session_id: local-7350fd1bc93ff9856d8553a6c895bcf6b4015adaa64d734c627bccf96965f47d
importance: 7
confidence: 1
---
# Summary

The user queried the 'kanban-worker' skill to understand the operational constraints and protocols for Hermes Kanban workers. The skill provides critical information on workspace management, tenant isolation, and the correct way to signal task completion or blocks.

## Facts
- The Kanban lifecycle (orient, work, heartbeat, block/complete) is auto-injected via KANBAN_GUIDANCE from agent/prompt_builder.py
- Workspace kinds include 'scratch' (temp), 'dir:<path>' (shared persistent), and 'worktree' (Git worktree)
- Tenant isolation requires prefixing persistent memory entries with the value of $HERMES_TENANT
- Handoffs use kanban_complete with structured summary and metadata, or kanban_block for review-required states

## Concepts
- Kanban lifecycle
- Tenant isolation
- Git worktree
- Multi-agent orchestration
- Hermes Kanban

## Files
- `agent/prompt_builder.py`

_Importance: 7 · Confidence: 1_
