---
type: FileRead
title: Read worktree group sorting logic in workspace-groups.ts
description: Inspected sidebar worktree-group ranking and git worktree lane merging in the desktop app
resource: agentmemory://observation/obs_ms7btry2_7b6780427cee
tags: ["TypeScript", "sidebar session grouping", "git worktree", "lane ranking and recency sorting", "Electron git probe", "backend session data", "fileread"]
timestamp: 2026-07-30T09:44:03.764695+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The read surfaced the sidebar's lane-ranking and git-worktree reconciliation logic for workspace groups. It defines a fixed tier order (home, trunk, branches/worktrees, kanban) plus recency-based ordering, and a merge helper that adds empty worktree lanes purely visually without touching backend session rows. This matters for understanding why the sidebar labels and orders lanes differently from raw backend data.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts, lines 140-220 read
- laneRank: isHome=0, isTrunkLane=1, isKanban=3, ordinary branches/worktrees=2 (lower sorts first)
- isTrunkLane requires group.isMain and label.toLowerCase() in TRUNK_BRANCHES
- laneActivity = max(sessionRecency) over group.sessions; empty lanes score 0 and sink last
- compareWorktreeGroups sorts by laneRank, then laneActivity descending, then label localeCompare with sensitivity 'base'; sortWorktreeGroups copies before sorting
- mergeRepoWorktreeGroups injects empty lanes from a git worktree list for visual enhancement only; never adds or moves session rows, degrades to no-op on remote backends
- liveBranchByPath and livePathByBranch maps reconcile linked worktree lane labels/paths to git truth (git identifies worktrees by checked-out branch, not directory)
- home lane labeled by main checkout live branch, defaulting to DEFAULT_BRANCH_LABEL; detached worktrees keep their dir label

## Concepts
- TypeScript
- sidebar session grouping
- git worktree
- lane ranking and recency sorting
- Electron git probe
- backend session data

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
