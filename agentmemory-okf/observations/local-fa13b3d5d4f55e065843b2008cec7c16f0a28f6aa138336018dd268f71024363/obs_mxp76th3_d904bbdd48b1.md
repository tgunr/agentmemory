---
type: Observation
title: Loaded kanban-worker skill documentation
description: Worker fetched pitfalls, examples, and edge cases for Hermes Kanban workers via skill_view
resource: agentmemory://observation/obs_mxp76th3_d904bbdd48b1
tags: ["kanban", "multi-agent collaboration", "Hermes Kanban", "workspace handling", "tenant isolation", "handoff metadata", "review-required", "workflow pitfalls", "observation"]
timestamp: 2026-12-15T21:12:37.047821+00:00
source: agentmemory
session_id: local-fa13b3d5d4f55e065843b2008cec7c16f0a28f6aa138336018dd268f71024363
importance: 3
confidence: 1
---
# Summary

The dispatched Kanban worker called skill_view to load the kanban-worker skill for deeper guidance on workspace handling, tenant isolation, and handoff formats. The skill documents scratch/dir/worktree workspace behavior, tenant-prefixed memory, and the review-required blocking pattern for code changes. This informs how the worker will structure its completion metadata and handoffs.

## Facts
- Skill: kanban-worker, version 2.0.0, platforms linux/macos/windows, environment kanban
- Tags: kanban, multi-agent, collaboration, workflow, pitfalls; related skill: kanban-orchestrator
- Lifecycle (orient → work → heartbeat → block/complete) is auto-injected as KANBAN_GUIDANCE from agent/prompt_builder.py; this skill supplies deeper detail
- Workspace kinds: scratch (fresh tmp dir, GC'd on archive), dir:<path> (shared persistent dir, absolute paths only), worktree (git worktree; create via git worktree add if .git missing)
- Tenant isolation: prefix persistent memory entries with $HERMES_TENANT to avoid cross-tenant leaks
- kanban_complete(summary=..., metadata=...) should include changed_files, tests_run, tests_passed, and decisions for coding tasks
- Review-required work should use kanban_block with reason prefixed "review-required: ", putting structured metadata in comments; reviewer unblocks via hermes kanban unblock <id>
- Tool call succeeded in 98ms with no error

## Concepts
- kanban
- multi-agent collaboration
- Hermes Kanban
- workspace handling
- tenant isolation
- handoff metadata
- review-required
- workflow pitfalls

## Files
- `agent/prompt_builder.py`

_Importance: 3 · Confidence: 1_
