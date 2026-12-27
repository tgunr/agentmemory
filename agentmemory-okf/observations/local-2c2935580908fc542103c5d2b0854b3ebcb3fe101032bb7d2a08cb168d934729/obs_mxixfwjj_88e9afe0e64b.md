---
type: file_edit
title: Resolve merge conflict in use-statusbar-items.tsx
description: Patch applying commit 799482227f feat(desktop): archive Projects from the sidebar and switch them from the statusbar
resource: agentmemory://observation/obs_mxixfwjj_88e9afe0e64b
tags: ["merge conflict resolution", "React hooks useStore and useMemo", "desktop app statusbar items", "projects picker sidebar scope", "file_edit"]
timestamp: 2026-12-11T11:53:07.711388+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The patch resolved a merge conflict between HEAD and commit 799482227f on the desktop app's statusbar hooks file. It kept the project-derived current project lookup and the single useWorkspaceStatusbarItem call, discarding the older conflicting implementation and projectName memo. This ensures the status bar and sidebar project tree share one source of truth for the active project.

## Facts
- Edited file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Patch removed conflict markers and the conflicting old block (useWorkspaceStatusbarItem with changeSessionCwd/currentCwd) and a projectNameForCwd memo derived from currentCwd and $projectTree.
- Kept new logic: projectTree = useStore($projectTree); activeProjectId = useStore($activeProjectId); projectScope = useStore($projectScope); currentProjectId = projectScope === ALL_PROJECTS ? activeProjectId : projectScope.
- Added currentProject useMemo filtering projectTree by currentProjectId, then defined workspaceItem via useWorkspaceStatusbarItem with busy, changeSessionCwd, currentCwd, focusedRowConnectionId, focusedRuntimeId, focusedWorkspaceRemote, offerLocalReveal, primaryFocused.
- Removed useChangeWorkspaceItem call and the per-session projectName derivation, consolidating project identity from the cached project tree (backend truth via projects.*).

## Concepts
- merge conflict resolution
- React hooks useStore and useMemo
- desktop app statusbar items
- projects picker sidebar scope

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 6 · Confidence: 1_
