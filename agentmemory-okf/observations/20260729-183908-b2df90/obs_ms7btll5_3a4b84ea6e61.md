---
type: FileRead
title: Workspace group path and session lane helpers
description: Read of sidebar/projects/workspace-groups.ts showing grouping, path identity, and worktree logic
resource: agentmemory://observation/obs_ms7btll5_3a4b84ea6e61
tags: ["TypeScript sidebar workspace grouping", "path normalization and canonical comparison keys", "Windows and UNC path detection", "kanban task worktrees and lane collapsing", "detached session handling", "backend frontend ID parity", "fileread"]
timestamp: 2026-07-30T09:43:55.525760+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 6
confidence: 1
---
# Summary

The read exposed the frontend logic that maps sessions and repos into sidebar workspace lanes. Key invariants around path identity, task worktree collapsing, detached sessions, and backend-compatible IDs are important for keeping the live overlay consistent with the backend tree.

## Facts
- The file defines sidebar workspace group state with optional isNoProject, repos of SidebarWorkspaceTree, sessionCount, optional lastActive, and optional previewSessions of SessionInfo.
- segments strips trailing slashes and mixed separators, splits on slash and backslash, and filters empty parts; normalizePath strips trailing separators and treats null/undefined as empty.
- isWindowsPath detects drive-letter paths, UNC paths, and backslash-rooted paths, while a single leading slash remains POSIX; this mirrors backend _is_windows_path.
- comparisonSegments lowercases Windows segments only, so C:\Work and c:/work compare equal while POSIX remains case-sensitive; pathKey builds a separator/case/trailing-slash agnostic comparison key and baseName returns the last segment.
- kanbanWorktreeDir matches only task worktrees under a .worktrees directory with a t_ hexadecimal folder, returning the parent .worktrees directory or null; user-named worktrees stay separate lanes.
- NO_PROJECT_ID is __no_project__ and must match the backend tree NO_PROJECT_ID; branchLaneId forms main-checkout lane ids as repoRoot::branch::branch and must match backend.
- isDetachedSession identifies sessions with neither cwd nor git_repo_root; these belong to the Home bucket and are the only rows the live overlay can hand it, while unplaceable rows with a cwd need backend probes.
- sessionRecency uses last_active, then started_at, then 0; TRUNK_BRANCHES includes main, master, trunk, and develop, feeding isTrunkLane.

## Concepts
- TypeScript sidebar workspace grouping
- path normalization and canonical comparison keys
- Windows and UNC path detection
- kanban task worktrees and lane collapsing
- detached session handling
- backend frontend ID parity

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 6 · Confidence: 1_
