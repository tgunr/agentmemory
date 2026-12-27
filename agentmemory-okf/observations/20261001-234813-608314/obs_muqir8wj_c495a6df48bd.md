---
type: FileRead
title: Viewed kanban-worker skill content
description: Deep-dive pitfalls/examples skill for Hermes Kanban dispatched workers
resource: agentmemory://observation/obs_muqir8wj_c495a6df48bd
tags: ["kanban worker lifecycle", "workspace handling", "tenant isolation", "review-required handoff", "KANBAN_GUIDANCE", "fileread"]
timestamp: 2026-10-02T05:25:05.102810+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Loaded the kanban-worker skill to understand worker lifecycle details, workspace handling by kind, tenant memory isolation rules, and recommended summary/metadata handoff patterns including the review-required block-and-comment workflow. Content was truncated before the full example set completed.

## Facts
- skill_view for "kanban-worker" succeeded; version 2.0.0, platforms linux/macos/windows, env kanban
- Lifecycle (6 steps) is auto-injected as KANBAN_GUIDANCE in system prompt; this skill provides deeper detail
- Workspace kinds: scratch (tmp, GC'd), dir:<abs path> (shared persistent, absolute path guaranteed), worktree (git worktree; create via git worktree add if .git missing)
- Tenant isolation: if HERMES_TENANT set, prefix persistent memory entries with tenant namespace to avoid cross-tenant leak
- Good handoff: kanban_complete with summary + metadata (changed_files, tests_run, tests_passed, decisions)
- review-required tasks: block instead of complete with reason prefixed "review-required: "; put structured metadata in a kanban_comment first (block only carries human-readable reason)
- Unblock flow: hermes kanban unblock <id> re-spawns worker with comment thread for follow-ups
- Related skill: kanban-orchestrator; tags: kanban, multi-agent, collaboration, workflow, pitfalls
- Output was truncated mid-example (review-required JSON snippet cut off)

## Concepts
- kanban worker lifecycle
- workspace handling
- tenant isolation
- review-required handoff
- KANBAN_GUIDANCE

## Files
- `agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
