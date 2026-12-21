---
type: FileRead
title: Read workspace-groups.ts sidebar tree interfaces
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts
resource: agentmemory://observation/obs_muwg0nqj_19cddde9accf
tags: ["TypeScript interfaces", "sidebar tree rendering", "backend-authoritative session grouping", "Hermes desktop", "fileread"]
timestamp: 2026-10-06T08:55:02.440731+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 4
confidence: 1
---
# Summary

Read workspace-groups.ts, which defines the TypeScript interfaces for the Hermes desktop sidebar project/session tree. The file establishes that session grouping is backend-authoritative (Python gateway), with the desktop only rendering the tree and holding pure helpers. Content was truncated before the full file could be captured.

## Facts
- Defines three TypeScript render-contract interfaces: SidebarSessionGroup, SidebarWorkspaceTree, SidebarProjectTree
- Session grouping is computed authoritatively on the backend (tui_gateway/project_tree.py, projects.tree / projects.project_sessions); desktop is a thin renderer that never decides session membership
- Includes pure helper `segments` for path splitting (ignores trailing slashes and mixed separators) and `filterNonCoreBranches` for branch filtering
- VISUAL-ONLY worktree enhancer injects empty lanes from `git worktree list`
- SidebarSessionGroup flags include isMain, isHome, isKanban, isGit, mode, sourceId, connectionId, profile
- File content was truncated around line 87 after the segments helper

## Concepts
- TypeScript interfaces
- sidebar tree rendering
- backend-authoritative session grouping
- Hermes desktop

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 4 · Confidence: 1_
