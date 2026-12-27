---
type: CommandRun
title: Grep located workspace statusbar hook usage in use-statusbar-items.tsx
description: Searched for useWorkspaceStatusbarItem, useChangeWorkspaceItem, currentProject, projectName in desktop shell hooks
resource: agentmemory://observation/obs_mxm4gpwa_73be858f66a2
tags: ["grep command", "React hooks", "useMemo", "desktop shell statusbar", "commandrun"]
timestamp: 2026-12-13T17:33:01.594070+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched use-statusbar-items.tsx for references to workspace statusbar hooks and project variables. The output confirms the desktop shell hook imports and invokes useWorkspaceStatusbarItem and useChangeWorkspaceItem, while deriving currentProject, currentProjectId, and projectName via useMemo for rendering project labels in the statusbar UI.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent against apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Line 20 imports useWorkspaceStatusbarItem from '@/app/shell/workspace-statusbar-item'
- Line 396 calls useWorkspaceStatusbarItem
- Line 407 memoizes projectName via projectNameForCwd(currentCwd)
- Line 415 computes currentProjectId from projectScope and activeProjectId
- Lines 417-419 memoize currentProject from projectTree by currentProjectId
- Line 422 calls useChangeWorkspaceItem(changeSessionCwd, currentCwd, busy, ...)
- currentProject referenced at lines 726, 744, and 757 for labels and project matching
- Exit code 0, status ok, duration 63ms

## Concepts
- grep command
- React hooks
- useMemo
- desktop shell statusbar

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
