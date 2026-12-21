---
type: FileRead
title: Workspace group reconciliation and dedupe logic
description: Read of workspace-groups.ts lines 220-300 in the desktop app
resource: agentmemory://observation/obs_ms7btsth_21df85755c6e
tags: ["workspace group reconciliation", "sidebar session grouping", "Git worktrees", "branch lanes", "path normalization", "session deduplication", "home checkout lane", "TypeScript", "fileread"]
timestamp: 2026-07-30T09:44:04.896138+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The observed code implements reconciliation of sidebar workspace groups for Git branch lanes and worktrees. It aligns labels and paths with live branch/path mappings, folds main-checkout lanes into a single home lane when known, and merges duplicate paths by retaining the lane with more sessions. The snippet stops before the final branch-label dedupe implementation.

## Facts
- The reconcile function handles SidebarSessionGroup values and returns early for groups where isMain or isKanban is true.
- It checks liveBranchByPath using normalizePath(group.path); if a live branch differs from group.label, it returns a copy with the updated label.
- If no live branch is found, it checks livePathByBranch using normalize(group.label); when the live path differs from group.path, it returns a copy with both id and path set to the live path.
- dedupeById removes duplicate SessionInfo entries by session.id using a Map and keeps the first occurrence for each id.
- For main groups, it gathers repo.groups where isMain, reconciles non-main groups, and if homeBranch exists appends a home lane with id branchLaneId(repo.id, homeBranch), label homeBranch, path repo.path, isMain true, isHome true, and deduplicated sessions from all main groups.
- If homeBranch is absent, it keeps the original main groups unchanged; comments state the home lane is always shown even with no sessions on the current branch, while remote backends without a probe or homeBranch keep main lanes untouched.
- Duplicate path merging keys non-main groups by normalizePath(group.path); if a path already exists, it replaces the existing merged entry only when the new group has more sessions and updates the map, otherwise it skips the duplicate.
- The snippet then builds seenIds and seenPaths sets and comments that dedupe by branch label should ensure a branch appears once even if it is checked out in a linked worktree and already has a session lane; the actual label-dedupe code is outside the returned range.

## Concepts
- workspace group reconciliation
- sidebar session grouping
- Git worktrees
- branch lanes
- path normalization
- session deduplication
- home checkout lane
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
