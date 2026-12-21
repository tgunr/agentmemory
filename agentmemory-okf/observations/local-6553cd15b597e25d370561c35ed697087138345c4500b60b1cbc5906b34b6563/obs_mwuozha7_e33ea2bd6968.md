---
type: FileRead
title: Read project_tree.py lane ID compatibility module
description: Pure project, repo, lane, and session tree builder with injected git resolution
resource: agentmemory://observation/obs_mwuozha7_e33ea2bd6968
tags: ["project tree builder", "lane ID compatibility", "git worktrees", "kanban lanes", "path identity", "desktop renderer state", "fileread"]
timestamp: 2026-11-24T12:49:56.287262+00:00
source: agentmemory
session_id: local-6553cd15b597e25d370561c35ed697087138345c4500b60b1cbc5906b34b6563
importance: 8
confidence: 1
---
# Summary

A file read exposed the project tree module's ID and lane schema plus its compatibility requirements with the desktop renderer. The builder injects git and existence behavior, folds kanban worktrees while preserving user worktrees, and defines a no-project home bucket. Emitted IDs and lane keys must remain byte-compatible with persisted renderer state.

## Facts
- The file defines a pure project-to-repo-to-lane-to-session tree builder; git resolution and existence checks are injected callables, with existence defaulting to true so remote-host projects remain visible.
- Renderer persisted state compatibility is mandatory: explicit project ids use p_<hex>, auto project and repo node ids use the repo root path, the home bucket is __no_project__, main lanes use <repoRoot>::branch::<branch>, kanban lanes use <repoRoot>::kanban, and linked worktree lanes use the worktree path folded under the main repo via a common-dir probe.
- Kanban task worktrees under .worktrees with a t_ plus hex id collapse into one kanban lane, while user-named directories under .worktrees remain their own lanes.
- Key constants are _TRUNK_BRANCHES with main, master, trunk, and develop; DEFAULT_BRANCH_LABEL is main; NO_PROJECT_ID is __no_project__; NO_PROJECT_LABEL is Home; and _MAX_SIBLING_PROBES is 4.
- Helpers include stamp_profile for stamping request-scope profiles onto session rows for cross-profile routing, plus _branch_lane_id, _kanban_lane_id, _segments, _is_windows_path, and _comparison_segments; Windows paths are case-insensitive for identity comparisons while display paths and emitted IDs keep original spelling.
- The tool output was truncated near the start of _comparison_segments, so the remainder of the implementation was not observed.

## Concepts
- project tree builder
- lane ID compatibility
- git worktrees
- kanban lanes
- path identity
- desktop renderer state

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 8 · Confidence: 1_
