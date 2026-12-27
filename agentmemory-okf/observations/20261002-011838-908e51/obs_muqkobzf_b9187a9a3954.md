---
type: FileRead
title: Read kanban-worker skill reference: pitfalls, workspace handling, handoff shapes
description: Deep-dive reference loaded automatically for every Kanban dispatched worker
resource: agentmemory://observation/obs_muqkobzf_b9187a9a3954
tags: ["Kanban worker lifecycle", "review-required handoff", "tenant isolation", "git worktree", "fileread"]
timestamp: 2026-10-02T06:18:48.361101+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

Loaded the kanban-worker reference doc which details workspace handling by kind, tenant-isolated memory prefixing, and recommended handoff shapes. For code-changing tasks it prescribes a review-required flow: comment structured JSON first, then block with prefixed reason, reserving kanban_complete for truly terminal work.

## Facts
- Workspace kinds: scratch (tmp, GC'd on archive), dir:path (shared persistent), worktree (git worktree; run git worktree add if .git missing)
- Tenant isolation: prefix persistent memory entries with tenant namespace when HERMES_TENANT is set
- Code tasks needing human review should kanban_comment structured JSON then kanban_block with reason prefixed "review-required: "
- kanban_complete is reserved for genuinely terminal tasks (typo fixes, docs, research writeups)
- Handoff metadata patterns documented for coding, research, and review tasks

## Concepts
- Kanban worker lifecycle
- review-required handoff
- tenant isolation
- git worktree

## Files
- `references/kanban-worker.md`

_Importance: 5 · Confidence: 1_
