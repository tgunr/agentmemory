---
type: FileRead
title: Inspect workspace-groups.ts implementation
description: Reading project/session logic in desktop app
resource: agentmemory://observation/obs_ms7bu0e2_714cb1753aeb
tags: ["project membership logic", "path prefix matching", "session color inheritance", "worktree handling", "fileread"]
timestamp: 2026-07-30T09:44:14.710190+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 5
confidence: 1
---
# Summary

The user inspected the logic governing how sessions are assigned to projects and how they inherit project colors. This code is central to how the sidebar organizes and visually represents workspace groups and sessions.

## Facts
- The function `liveSessionProjectId` determines a project ID based on session CWD or git_repo_root.
- It uses the longest prefix match from `explicitProjects` to resolve the project ID.
- A fallback mechanism exists where the `repoRoot` is returned if no explicit project matches.
- `sessionProjectColor` derives color from the project identified by `liveSessionProjectId`.
- Logic includes handling for kanban worktrees and preventing the "grouped but grey" bug.

## Concepts
- project membership logic
- path prefix matching
- session color inheritance
- worktree handling

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 5 · Confidence: 1_
