---
type: FileRead
title: Project store atoms and helpers in projects.ts
description: Lines 55-120 of apps/desktop/src/store/projects.ts
resource: agentmemory://observation/obs_muo2a5ke_2ea74d11461a
tags: ["nanostores atom/computed", "project tree", "session ownership", "RPC availability", "project scope", "fileread"]
timestamp: 2026-09-30T12:08:21.419418+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the middle section of the desktop project store. It defines the core nanostores atoms for project membership, the authoritative project tree, session ownership computation, RPC availability probing, scanning state, project entry logic, and root cwd derivation.

## Facts
- `$projects` atom holds ProjectInfo[]; `$activeProjectId` atom holds null | string
- `$projectTree` (SidebarProjectTree[]) is the authoritative project→repo→lane tree; `$projectTreeLoading` tracks load state
- `$projectOwnerBySessionId` is computed from `$projectTree` via projectOwnerBySessionId, the single authority for session ownership
- `$projectsRpcAvailable` is boolean | null; false when backend predates projects.* JSON-RPC surface
- `markProjectsRpcSuccess`/`markProjectsRpcFailure`/`projectsStaleBackendError` manage RPC availability and stale-backend errors
- `$reposScanning` atom tracks disk scan in flight
- `enterProject(id)` sets project scope and records feature use; calls setActiveProject only when id starts with `p_`
- `projectRootCwd(project)` returns trimmed project.path or first repo path with a path

## Concepts
- nanostores atom/computed
- project tree
- session ownership
- RPC availability
- project scope

## Files
- `apps/desktop/src/store/projects.ts`

_Importance: 3 · Confidence: 1_
