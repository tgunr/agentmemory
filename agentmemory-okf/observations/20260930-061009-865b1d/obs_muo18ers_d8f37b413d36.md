---
type: CommandRun
title: Searched SessionContext refs and inspected projects store
description: Ran grep and sed in ~/.hermes/hermes-agent/apps/desktop to find session-context usage and view project store atoms
resource: agentmemory://observation/obs_muo18ers_d8f37b413d36
tags: ["Zustand atoms", "project tree state management", "session-context", "commandrun"]
timestamp: 2026-09-30T11:39:00.421359+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Searched the desktop app source for SessionContext/session-context references across 12 files, then inspected src/store/projects.ts lines 55-110. The store reveals $projectTree as the authoritative project membership source, with RPC availability probing and enterProject scoping logic. This establishes how project ownership and session-to-project mapping are managed in the sidebar state.

## Facts
- 11 files matched SessionContext/session-context under src, including session-row.tsx, session-tile.tsx, session-context-drift.ts, use-session-actions/index.ts
- src/store/projects.ts defines atoms $projects, $activeProjectId, $projectTree, $projectTreeLoading, $projectOwnerBySessionId, $projectsRpcAvailable, $reposScanning
- $projectTree is documented as the single source of project membership; the desktop no longer derives it
- enterProject(id) sets $projectScope and persists active project only for ids starting with 'p_'
- grep for projectTreeError failed due to trailing backslash regex error; sed showed lines 55-110 of projects.ts

## Concepts
- Zustand atoms
- project tree state management
- session-context

## Files
- `src/store/projects.ts`
- `src/app/chat/sidebar/session-row.tsx`
- `src/app/chat/sidebar/session-actions-menu.tsx`
- `src/app/session/hooks/session-context-drift.ts`
- `src/app/session/hooks/use-session-actions/index.ts`

_Importance: 5 · Confidence: 1_
