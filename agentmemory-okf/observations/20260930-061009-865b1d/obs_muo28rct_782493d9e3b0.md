---
type: Search
title: Gateway and store atom locations in desktop app
description: Grepped desktop app stores to locate gateway state, connection registry, project, and profile atoms
resource: agentmemory://observation/obs_muo28rct_782493d9e3b0
tags: ["Jotai atoms", "gateway state", "connection registry", "profile activation", "project store", "search"]
timestamp: 2026-09-30T12:07:16.344381+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

The command inspected the desktop app's Jotai-style store modules to map where gateway, connection, project, and profile state live. This establishes the relevant atom and helper definitions for understanding or modifying gateway/connection behavior.

## Facts
- src/store/gateway.ts line 653 exports reportPrimaryGatewayState(state: ConnectionState): void, which calls reportGatewayState(g.primaryProfile, state).
- src/store/gateway.ts setActive(profile: string) calls beginGatewayActivation() and applyActive(profile, activationEpoch).
- src/store/session.ts line 952 exports const $gatewayState = atom<ConnectionState>('idle').
- src/store/connection-registry-state.ts line 7 exports const $connectionsRegistry = atom<DesktopConnectionsRegistry | null>(null).
- src/store/projects.ts exports $projects (line 57), $activeProjectId (line 58), $projectTree (line 64), $projectTreeLoading (line 65), $projectOwnerBySessionId (line 70), $projectsRpcAvailable (line 74), $reposScanning (line 91), and dialog/request atoms including $projectDialog (1296), $worktreeRefreshToken (1333), $startWorkSessionRequest (1436), $newProjectDropPlacement (1450), $newProjectSessionRequest (1458), and $worktreeDialog (1476).
- src/store/projects.ts contains no matching Error/error atom or export lines.
- src/store/profile.ts line 57 exports const $activeProfile = atom<string>('default'), and line 62 exports const $profiles = atom<ProfileInfo[]>(NO_PROFILES).

## Concepts
- Jotai atoms
- gateway state
- connection registry
- profile activation
- project store

## Files
- `src/store/gateway.ts`
- `src/store/session.ts`
- `src/store/connection-registry-state.ts`
- `src/store/projects.ts`
- `src/store/profile.ts`

_Importance: 4 · Confidence: 1_
