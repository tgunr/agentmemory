---
type: FileRead
title: Read workspace-groups.ts worktree lane and overlay logic
description: Inspecting sidebar workspace group merging and live session overlay code (lines 300-380)
resource: agentmemory://observation/obs_ms7btzio_e1c2a108a8c3
tags: ["TypeScript", "workspace groups", "git worktrees", "sidebar layout", "live session overlay", "path comparison", "kanban folding", "fileread"]
timestamp: 2026-07-30T09:44:13.579350+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 3
confidence: 1
---
# Summary

The code merges discovered git worktrees into sidebar workspace groups while filtering home and kanban worktrees and deduplicating by id, label, and path. It then overlays live sessions from the $sessions store onto the backend tree snapshot, resolving project membership by longest explicit project folder or repo root so new worktree sessions appear immediately.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts, lines 300-380.
- Worktree merging skips the main checkout when homeBranch is set, skips non-main worktrees detected by kanbanWorktreeDir so they fold into the session-derived ::kanban bucket, and deduplicates using seenIds, lowercased seenLabels, and seenPaths.
- Labels use trimmed branch name, falling back to baseName(path) or path; ids use branchLaneId(repo.id, label) for main worktrees and the worktree path otherwise; merged groups are passed through sortWorktreeGroups.
- A live session overlay adds sessions from the $sessions store at render time onto the backend tree snapshot (sessions with at least one message, refreshed at turn boundaries); overlay is additive and the backend still owns membership, structure, counts, and history.
- isPathUnder performs segment-wise comparison using comparisonSegments, requiring the folder path to equal or be a prefix of the target path.
- Live session project placement uses the longest-prefix explicit project folder, else the repo root as auto-project; an in-tree linked worktree such as repoRoot/.worktrees/slug belongs to the same project, while cwd-less sessions, kanban-task worktrees, and outside-repo sibling worktrees not under an explicit project return null.
- An explicit project folder match is authoritative even when the session cwd sits outside its recorded repo root, covering mid-session relocation or sibling worktrees of a project repo.

## Concepts
- TypeScript
- workspace groups
- git worktrees
- sidebar layout
- live session overlay
- path comparison
- kanban folding

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
