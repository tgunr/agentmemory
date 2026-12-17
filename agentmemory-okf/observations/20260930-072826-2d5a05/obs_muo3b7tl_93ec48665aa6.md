---
type: discovery
title: Project state and registry exploration
description: Investigating project identity, registry, and scope management
resource: agentmemory://observation/obs_muo3b7tl_93ec48665aa6
tags: ["atom state management", "persistent state", "project scope", "connection registry", "discovery"]
timestamp: 2026-09-30T12:37:10.614905+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

Executed a series of grep commands to map out the project state management architecture. Identified key atoms for connection registry, gateway profiles, project scope, and project tree data within the desktop application store.

## Facts
- NO_PROJECT_ID is defined as '__no_project__' in workspace-groups.ts
- $connectionsRegistry is an atom in store/connection-registry-state.ts
- $activeGatewayProfile is an atom in store/profile.ts
- $projectScope uses a persistentAtom with key 'hermes.desktop.projectScope'
- $activeProjectId, $projectTree, and $projectsRpcAvailable are exported from store/projects.ts

## Concepts
- atom state management
- persistent state
- project scope
- connection registry

## Files
- `app/chat/sidebar/projects/workspace-groups.ts`
- `store/connection-registry-state.ts`
- `store/profile.ts`
- `store/project-scope.ts`
- `store/projects.ts`

_Importance: 5 · Confidence: 1_
