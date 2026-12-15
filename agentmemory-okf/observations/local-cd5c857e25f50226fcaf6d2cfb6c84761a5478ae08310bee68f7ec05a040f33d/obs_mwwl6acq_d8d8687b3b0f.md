---
type: FileRead
title: Read project-menu.tsx
description: Inspecting project management actions in the sidebar
resource: agentmemory://observation/obs_mwwl6acq_d8d8687b3b0f
tags: ["React hooks", "i18n", "optimistic UI", "undo pattern", "conditional rendering", "fileread"]
timestamp: 2026-11-25T20:38:47.786023+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user read the project menu component to understand how project lifecycle actions (delete, archive, hide) are handled. The code reveals a distinction between auto-generated projects and user-created projects, specifically regarding which menu actions are available.

## Facts
- File implements project actions: removeAuto, confirmDelete, archive, and identityItems.
- Auto projects (project.isAuto) have limited actions compared to explicit projects.
- Archive action is reversible via a notification toast with an 8-second undo window.
- The UI distinguishes between "auto" projects and explicit projects for menu items like Rename and Add Folder.

## Concepts
- React hooks
- i18n
- optimistic UI
- undo pattern
- conditional rendering

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
