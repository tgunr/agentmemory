---
type: discovery
title: Kanban Worker skill: pitfalls, workspace handling, handoff shapes
description: Deeper detail loaded for dispatched Kanban workers; lifecycle lives in auto-injected KANBAN_GUIDANCE.
resource: agentmemory://observation/obs_muny3m54_389defcc8316
tags: ["Kanban worker lifecycle", "review-required handoff", "tenant isolation", "git worktree workspace", "discovery"]
timestamp: 2026-09-30T10:11:17.845420+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Loaded the kanban-worker skill which documents pitfalls, examples, and edge cases for Hermes Kanban workers. Covers workspace kind behaviors, tenant isolation for memory, and recommended shapes for kanban_complete and review-required handoffs including comment-based metadata.

## Facts
- Skill "kanban-worker" v2.0.0 loaded for Hermes Kanban dispatched workers; lifecycle (6 steps) is auto-injected as KANBAN_GUIDANCE in system prompt.
- Workspace kinds: scratch (private tmp dir, GC'd on archive), dir:<path> (shared persistent, absolute path), worktree (git worktree; run git worktree add if .git missing).
- Tenant isolation: when $HERMES_TENANT set, prefix persistent memory entries with tenant namespace.
- kanban_complete handoff should include summary + metadata (changed_files, tests_run, tests_passed, decisions).
- Review-required tasks: block instead of complete with reason prefixed "review-required: ", and write structured metadata via kanban_comment first (durable annotation channel).
- Reviewer can unblock via hermes kanban unblock <id>, re-spawning worker with comment thread.

## Concepts
- Kanban worker lifecycle
- review-required handoff
- tenant isolation
- git worktree workspace

## Files
- `agent/prompt_builder.py`

_Importance: 5 · Confidence: 1_
