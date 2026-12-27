---
type: discovery
title: Loaded kanban-worker skill (v2.0.0)
description: Deeper pitfalls/examples for Hermes Kanban workers; lifecycle auto-injected as KANBAN_GUIDANCE
resource: agentmemory://observation/obs_mupwfcgk_f96423d5ba60
tags: ["Kanban worker lifecycle", "Multi-agent collaboration", "Review-required handoff", "Tenant isolation", "discovery"]
timestamp: 2026-10-01T18:59:58.288338+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Viewed the kanban-worker skill to understand workspace handling, tenant isolation, and recommended handoff shapes. The skill provides deeper detail beyond the auto-injected KANBAN_GUIDANCE lifecycle, including when to block for human review versus complete.

## Facts
- Skill kanban-worker v2.0.0, platforms linux/macos/windows, environment kanban; related skill kanban-orchestrator
- Workspace kinds: scratch (private tmp, GC'd on archive), dir:<path> (shared persistent, absolute path guaranteed), worktree (git worktree; create with git worktree add if .git missing)
- Tenant isolation: prefix persistent memory entries with $HERMES_TENANT (e.g. "business-a: ...") to avoid cross-tenant leakage
- Coding task handoff uses kanban_complete with summary plus metadata (changed_files, tests_run, tests_passed, decisions)
- Review-required tasks: use kanban_block with reason prefixed "review-required: " and store structured metadata (changed files, test counts, diff/PR url) via kanban_comment first
- Reviewer approves via hermes kanban unblock <id>, re-spawning worker with comment thread

## Concepts
- Kanban worker lifecycle
- Multi-agent collaboration
- Review-required handoff
- Tenant isolation

_Importance: 4 · Confidence: 1_
