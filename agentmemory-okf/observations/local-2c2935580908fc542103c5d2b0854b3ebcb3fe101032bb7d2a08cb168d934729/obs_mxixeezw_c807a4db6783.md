---
type: FileRead
title: Read workspace-statusbar-item.tsx in hermes-agent desktop app
description: Inspected the Classic/Portal status bar workspace chip hook
resource: agentmemory://observation/obs_mxixeezw_c807a4db6783
tags: ["React hook", "nanostores", "status bar component", "workspace management", "fileread"]
timestamp: 2026-12-11T11:51:58.316305+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

Read the first ~120 lines of the workspace status bar item component in the hermes-agent desktop app. The file defines a React hook powering the live workspace/folder chip shown in Classic's status bar, Portal's bottom status bar, and Portal's System popover. Output was truncated mid-function.

## Facts
- File path: apps/desktop/src/app/shell/workspace-statusbar-item.tsx
- Exports useWorkspaceStatusbarItem hook with options: busy, changeSessionCwd, currentCwd, focusedRowConnectionId, focusedRuntimeId, focusedWorkspaceRemote, offerLocalReveal, primaryFocused
- Uses nanostores ($projectTree, $gatewayState), project helpers (projectNameForCwd, projectIdForCwd, projectRootCwd, refreshProjectTree, scanAndRecordRepos, setActiveProject, requestStartHomeSession), and useChangeWorkspaceItem hook
- MAX_PICKABLE_PROJECTS constant is 8; pickableProjects derived from $projectTree filtering out isNoProject entries
- handleMenuOpenChange triggers refreshProjectTree + scanAndRecordRepos when gateway open and project tree empty
- isHome is true when currentCwd is empty; homeItem is a StatusbarMenuItem with checked state

## Concepts
- React hook
- nanostores
- status bar component
- workspace management

## Files
- `apps/desktop/src/app/shell/workspace-statusbar-item.tsx`

_Importance: 3 · Confidence: 1_
