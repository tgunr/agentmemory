---
type: FileRead
title: Kanban worker reference: pitfalls, workspace handling, handoff shapes
description: references/kanban-worker.md from the kanban skill
resource: agentmemory://observation/obs_muqjm9l1_4129d62f4b11
tags: ["kanban worker lifecycle", "workspace handling", "review-required handoff", "tenant isolation", "fileread"]
timestamp: 2026-10-02T05:49:12.322552+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read the kanban-worker reference skill detailing workspace handling rules, tenant memory isolation, and recommended handoff shapes for coding, review-required, research, and review tasks. Key guidance: review-required work should block (not complete) with structured metadata in a comment, and kanban_complete is reserved for truly terminal work.

## Facts
- Workspace kinds: scratch (tmp, GC'd), dir:<path> (shared persistent), worktree (git worktree; create via git worktree add if .git missing)
- Tenant isolation: prefix persistent memory entries with tenant namespace when $HERMES_TENANT is set
- Coding task handoff uses kanban_complete with summary + metadata (changed_files, tests_run, tests_passed, decisions)
- Review-required tasks: drop structured metadata into a kanban_comment first, then kanban_block with reason prefixed "review-required: "
- kanban_complete is only for genuinely terminal tasks (typo fixes, docs, research writeups); most code changes need review
- Research task handoff includes sources_read, recommendation, benchmarks metadata

## Concepts
- kanban worker lifecycle
- workspace handling
- review-required handoff
- tenant isolation

## Files
- `references/kanban-worker.md`

_Importance: 5 · Confidence: 1_
