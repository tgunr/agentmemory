---
type: FileRead
title: Inspect workspace-groups.ts logic
description: Reading implementation of lane reconciliation and worktree detection
resource: agentmemory://observation/obs_ms7bu19u_de9df5f0abd2
tags: ["git worktree detection", "optimistic UI reconciliation", "sidebar workspace grouping", "path normalization", "fileread"]
timestamp: 2026-07-30T09:44:15.852977+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The user is examining the logic responsible for organizing repository sessions into "lanes" in the sidebar. This includes how worktrees are detected and how the UI reconciles the backend state with live session updates and user deletions.

## Facts
- The `liveLaneForRepo` function determines the sidebar group for a repository, supporting git worktrees via a regex match on `.worktrees/` paths.
- The `overlayRepoLanes` function performs optimistic updates by reconciling a repository's workspace tree against live session info and a set of removed session IDs.
- Worktree lanes are identified by their specific directory path rather than nesting under the main repo root to allow for external worktree locations.

## Concepts
- git worktree detection
- optimistic UI reconciliation
- sidebar workspace grouping
- path normalization

## Files
- `src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 5 · Confidence: 1_
