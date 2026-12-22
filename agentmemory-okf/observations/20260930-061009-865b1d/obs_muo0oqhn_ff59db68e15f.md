---
type: CommandRun
title: Enumerated public exports in desktop projects store
description: grep of exported atoms, functions, and interfaces in src/store/projects.ts
resource: agentmemory://observation/obs_muo0oqhn_ff59db68e15f
tags: ["Zustand atoms", "proyecto-store", "project state management", "desktop app exports", "commandrun"]
timestamp: 2026-09-30T11:23:42.489312+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Ran a grep to list all named exports in the desktop app's projects Zustand-style store. The output reveals the public API surface: atoms for project and session state, async thunks for project CRUD and repo/worktree operations, and several TypeScript interfaces. This defines the core project management domain model used by the desktop frontend.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- Exported atoms include $projects, $activeProjectId, $projectTree, $projectTreeLoading, $projectsRpcAvailable, $reposScanning, $projectDialog, $worktreeRefreshToken, $startWorkSessionRequest, $newProjectDropPlacement, $newProjectSessionRequest, $worktreeDialog
- Computed export: $projectOwnerBySessionId derived from $projectTree
- Exported project lifecycle functions: enterProject, goToProject, refreshProjects, createProject, renameProject, updateProject, setProjectAppearance, addProjectFolder, deleteProject, setActiveProject
- Exported session/worktree functions: followActiveSessionCwd, fetchProjectSessions, moveSessionToProject, refreshWorktrees, startWorkInRepo, listRepoBranches, switchBranchInRepo, requestStartWorkSession, removeWorktreePath
- Exported interfaces/types: RepoDiscoveryPolicy, CreateProjectInput, ProjectDialogState, StartWorkSessionRequest, NewProjectSessionRequest, WorktreeDialogState
- Line numbers range from 57 to 1534+, indicating a large store module

## Concepts
- Zustand atoms
- proyecto-store
- project state management
- desktop app exports

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
