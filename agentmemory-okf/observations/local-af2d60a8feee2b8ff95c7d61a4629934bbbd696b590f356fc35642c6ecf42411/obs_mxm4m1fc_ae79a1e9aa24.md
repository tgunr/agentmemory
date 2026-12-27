---
type: FileRead
title: Read workspace-statusbar-item.tsx hook implementation
description: Classic/Portal status bar workspace/folder chip hook
resource: agentmemory://observation/obs_mxm4m1fc_ae79a1e9aa24
tags: ["React hook", "status bar item", "workspace switching", "nanostores", "fileread"]
timestamp: 2026-12-13T17:37:09.816183+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

Read the workspace status bar item hook that renders the live folder/project chip across Classic and Portal. It derives home state from currentCwd, computes pickable projects, and gates workspace changes on focus/runtime conditions. The tool output was truncated before the full returned StatusbarItem structure.

## Facts
- File: apps/desktop/src/app/shell/workspace-statusbar-item.tsx
- Exports useWorkspaceStatusbarItem(options: WorkspaceStatusbarItemOptions): StatusbarItem
- MAX_LISTED_PROJECTS = 8 controls how many projects show directly vs under More projects
- isHome derived as !currentCwd; projectName and activeProjectId derived from currentCwd when not home
- canChangeWorkspace is true only when primaryFocused is false and a focusedRuntimeId exists and not focusedOnOtherGateway
- pickableProjects filters projectTree to non-noProject entries with a root cwd
- handleMenuOpenChange refreshes project tree and scans repos when gateway open and tree empty
- Output was truncated mid-return in the tool result

## Concepts
- React hook
- status bar item
- workspace switching
- nanostores

## Files
- `apps/desktop/src/app/shell/workspace-statusbar-item.tsx`

_Importance: 3 · Confidence: 1_
