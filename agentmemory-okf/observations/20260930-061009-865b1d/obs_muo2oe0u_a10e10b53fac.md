---
type: Search
title: Locate exported store atoms and helpers in desktop app
description: Search across src/store and sidebar modules for project/session/profile/registry symbols
resource: agentmemory://observation/obs_muo2oe0u_a10e10b53fac
tags: ["nanostores atoms", "desktop app state management", "project scope", "search"]
timestamp: 2026-09-30T12:19:25.565268+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Searched the desktop app's store modules to map where key reactive atoms and helpers are defined. Located all requested exports with exact file paths and line numbers; the connection registry entry shape query returned no matches, indicating those fields may live elsewhere or use different names.

## Facts
- src/store/projects.ts:58 exports $activeProjectId = atom<null | string>(null)
- src/store/projects.ts:64 exports $projectTree = atom<SidebarProjectTree[]>([])
- src/store/projects.ts:65 exports $projectTreeLoading = atom(false)
- src/store/projects.ts:74 exports $projectsRpcAvailable = atom<boolean | null>(null)
- src/store/projects.ts:121 exports goToProject(id, options?) function
- src/store/session.ts:951 exports $connection = atom<HermesConnection | null>(null)
- src/store/session.ts:952 exports $gatewayState = atom<ConnectionState>('idle')
- src/store/profile.ts:298 exports $activeGatewayProfile = atom<string>('default')
- src/store/connection-registry-state.ts:7 exports $connectionsRegistry = atom<DesktopConnectionsRegistry | null>(null)
- src/store/project-scope.ts:19 exports $projectScope = persistentAtom<string>(PROJECT_SCOPE_KEY, ALL_PROJECTS, ...)
- src/app/chat/sidebar/projects/workspace-groups.ts:163 exports NO_PROJECT_ID = '__no_project__'
- The "entry shape" grep for label/remoteHost/mode in connection-registry-state.ts returned no matches

## Concepts
- nanostores atoms
- desktop app state management
- project scope

## Files
- `src/store/projects.ts`
- `src/store/session.ts`
- `src/store/profile.ts`
- `src/store/connection-registry-state.ts`
- `src/store/project-scope.ts`
- `src/app/chat/sidebar/projects/workspace-groups.ts`

_Importance: 3 · Confidence: 1_
