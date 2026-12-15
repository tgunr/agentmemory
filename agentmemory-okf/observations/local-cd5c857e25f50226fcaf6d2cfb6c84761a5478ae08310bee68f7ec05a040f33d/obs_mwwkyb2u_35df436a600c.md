---
type: CommandRun
title: Inspect project creation logic and types
description: Reading store/projects.ts and searching for interfaces in types/hermes.ts
resource: agentmemory://observation/obs_mwwkyb2u_35df436a600c
tags: ["Optimistic UI updates", "RPC (Remote Procedure Call)", "Svelte stores", "Context safety", "TypeScript interfaces", "commandrun"]
timestamp: 2026-11-25T20:32:35.478457+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The user executed a command to inspect the implementation of `createProject` and the structure of `ProjectInfo`/`CreateProjectInput`. This helps understand how projects are persisted, how the UI state is updated optimistically, and how RPC errors/context changes are handled.

## Facts
- The `createProject` function uses `gatewayRequestOn` with the `projects.create` RPC method.
- `projectInfoToTreeNode` maps `ProjectInfo` to a `SidebarProjectTree` node for optimistic UI updates.
- The creation logic handles context shifts via `stillOnWritableProjectOwner` to prevent overwriting files if the user's context changed during the RPC.
- Successful creation updates `$projects` and `$projectTree` stores and optionally sets `$activeProjectId`.

## Concepts
- Optimistic UI updates
- RPC (Remote Procedure Call)
- Svelte stores
- Context safety
- TypeScript interfaces

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/types/hermes.ts`

_Importance: 5 · Confidence: 1_
