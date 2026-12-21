---
type: FileRead
title: Read projects.ts: projectNameForCwd and followActiveSessionCwd
description: Desktop store helper resolves project labels by cwd and follows relocated sessions
resource: agentmemory://observation/obs_mvxqdqg8_368930a9ceac
tags: ["project tree resolution", "longest-prefix path matching", "cwd-based project lookup", "session cwd relocation", "auto-project filtering", "sidebar grouped mode", "desktop/TUI naming parity", "worktree detection", "fileread"]
timestamp: 2026-11-01T11:12:37.148417+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The desktop projects store defines projectNameForCwd for longest-prefix project label resolution and followActiveSessionCwd to re-anchor the UI after a session's agent moves into another repo/worktree. Following a move requires refreshing projects and the tree before resolving the project id, then forcing the sidebar into grouped mode so the scope change is visible. Auto-projects and the Home bucket are deliberately excluded so session naming stays consistent between the desktop app and TUI.

## Facts
- projectNameForCwd(cwd) trims cwd, returns null if empty; iterates $projectTree.get() skipping projects with isAuto or isNoProject.
- Candidate paths per project = project.path plus every repo.path and repo.groups[].path; picks the longest path that isUnderPath(p, target) and returns its project.label.
- Comment: auto-projects and the synthetic Home bucket have no human name, so their sessions keep the cwd-leaf label, matching backend `_project_info_for_cwd` (only resolves projects.db rows) so desktop and TUI name sessions identically.
- followActiveSessionCwd(cwd) trims cwd, returns early if empty, then awaits Promise.all([refreshProjects(), refreshProjectTree()]).
- Resolves projectId via projectIdForCwd(target) only after the refresh so just-created/auto projects are in the tree.
- If projectId found: calls setSidebarAgentsGrouped(true) because the Projects tree only renders in grouped mode, then enterProject(projectId) when it differs from $projectScope.get().
- Comment notes the active session's agent relocated itself via terminal (created/entered another repo or worktree), backend re-anchors cwd and emits session.info; caller gates this on a real same-session cwd move so plain session switches never reach it.
- File continues after line 300 with a function that issues a request on whichever gateway is currently active, reconnecting once.

## Concepts
- project tree resolution
- longest-prefix path matching
- cwd-based project lookup
- session cwd relocation
- auto-project filtering
- sidebar grouped mode
- desktop/TUI naming parity
- worktree detection

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
