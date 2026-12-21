---
type: FileRead
title: Read sidebar project tree type definitions
description: workspace-groups.ts in Hermes desktop app
resource: agentmemory://observation/obs_mxaeootm_a7126f406383
tags: ["TypeScript interfaces", "sidebar session grouping", "Hermes desktop renderer contract", "fileread"]
timestamp: 2026-12-05T12:45:55.498889+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 4
confidence: 1
---
# Summary

Read the TypeScript module defining the render contract for sidebar project/worktree/session tree interfaces. The desktop app does not decide session membership; it only renders lanes provided by the backend, with a few pure helpers and a visual-only worktree enhancer.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts
- Defines TypeScript interfaces SidebarSessionGroup, SidebarWorkspaceTree, SidebarProjectTree
- Session grouping is computed authoritatively on backend (tui_gateway/project_tree.py); desktop is a thin renderer
- SidebarSessionGroup has visual flags: isMain, isHome, isKanban, isGit, plus mode/sourceId/connectionId/profile fields
- SidebarWorkspaceTree holds repo branch/worktree lanes; SidebarProjectTree holds repo subtree with auto/no-project/gateway flags
- File output was truncated mid-way through SidebarProjectTree definition

## Concepts
- TypeScript interfaces
- sidebar session grouping
- Hermes desktop renderer contract

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 4 · Confidence: 1_
