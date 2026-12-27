---
type: FileRead
title: Read project store source lines 1240-1330
description: src/store/projects.ts in desktop app
resource: agentmemory://observation/obs_muo0fjg6_911a5a1becc7
tags: ["project deletion with rollback", "atom state management", "gateway RPC requests", "project dialog state machine", "fileread"]
timestamp: 2026-09-30T11:16:33.459506+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read a slice of the project store showing project deletion logic, active project switching, and the project dialog state machine. The deletion flow captures membership before cache removal, optimistically updates local state, then persists via gateway with rollback on failure, resetting to intro draft if the deleted project owned the open session.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts, lines 1240-1330
- deleteProject(id) filters project/tree from cache, resets active project if deleted, kicks open session to intro draft, persists via gateway 'projects.delete' with rollback, then refreshes project tree
- setActiveProject(id) calls gateway 'projects.set_active' and updates $activeProjectId atom
- ProjectDialogState interface defines modes: 'add-folder', 'create', 'rename' with optional projectId and name
- $projectDialog atom holds null | ProjectDialogState for sidebar project management dialog
- Dialog functions: openProjectCreate, openProjectRename, openProjectAddFolder, closeProjectDialog, clearNewProjectDropPlacement
- openProjectCreate checks $projectsRpcAvailable before allowing creation, warns on stale backend

## Concepts
- project deletion with rollback
- atom state management
- gateway RPC requests
- project dialog state machine

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
