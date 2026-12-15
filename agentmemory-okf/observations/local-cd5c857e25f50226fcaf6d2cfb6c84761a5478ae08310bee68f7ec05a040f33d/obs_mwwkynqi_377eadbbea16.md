---
type: FileRead
title: Read Project Menu Component
description: Inspecting project-menu.tsx for sidebar project actions
resource: agentmemory://observation/obs_mwwkynqi_377eadbbea16
tags: ["React component", "Nanostores", "Undo pattern", "Sidebar UI", "fileread"]
timestamp: 2026-11-25T20:32:51.882054+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The file contains the logic for the project menu in the sidebar. It manages different action sets based on whether a project was automatically detected or explicitly added by the user.

## Facts
- File: apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx
- Component uses useProjectActions hook to handle project management (archive, delete, rename, etc.)
- Distinguishes between 'auto projects' (dismissible/hiddable) and 'explicit projects' (deletable/renamable)
- Uses Nanostores for state management (@nanostores/react)
- Implements an undo mechanism via notifications for dismissed auto projects

## Concepts
- React component
- Nanostores
- Undo pattern
- Sidebar UI

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
