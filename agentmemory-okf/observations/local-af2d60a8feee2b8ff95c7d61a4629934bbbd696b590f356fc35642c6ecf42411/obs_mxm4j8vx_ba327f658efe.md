---
type: CommandRun
title: Located useChangeWorkspaceItem and useWorkspaceStatusbarItem usages in desktop shell
description: grep over apps/desktop/src plus shell directory listing
resource: agentmemory://observation/obs_mxm4j8vx_ba327f658efe
tags: ["React custom hooks", "workspace statusbar item", "desktop shell", "commandrun"]
timestamp: 2026-12-13T17:34:59.517820+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the Hermes desktop app source for references to two React custom hooks, useChangeWorkspaceItem and useWorkspaceStatusbarItem, and listed the shell directory. The results show the hooks are defined in the hooks and shell folders respectively, consumed by workspace-statusbar-item.tsx and use-statusbar-items.tsx, and exercised by a test file. This maps out where workspace status bar item behavior is implemented and tested.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent, duration 1542 ms, exit code 0
- useChangeWorkspaceItem is defined in apps/desktop/src/app/shell/hooks/use-change-workspace.ts:24
- useWorkspaceStatusbarItem is defined in apps/desktop/src/app/shell/workspace-statusbar-item.tsx:59
- workspace-statusbar-item.tsx imports useChangeWorkspaceItem and calls it at line 82
- use-statusbar-items.tsx imports useWorkspaceStatusbarItem (line 20), calls it at line 396, and calls useChangeWorkspaceItem at line 422
- workspace-statusbar-item.test.tsx imports and tests useWorkspaceStatusbarItem (lines 7, 48, 79)
- Shell directory contains components such as workspace-statusbar-item.tsx, hooks/, model-menu-panel.tsx, portal-session-tab.tsx, prompt-cache-statusbar.tsx, and others

## Concepts
- React custom hooks
- workspace statusbar item
- desktop shell

## Files
- `apps/desktop/src/app/shell/workspace-statusbar-item.tsx`
- `apps/desktop/src/app/shell/workspace-statusbar-item.test.tsx`
- `apps/desktop/src/app/shell/hooks/use-change-workspace.ts`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 4 · Confidence: 1_
