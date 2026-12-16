---
type: FileRead
title: Read session-context.ts
description: Inspecting the session context read model
resource: agentmemory://observation/obs_muo3avfj_a88a2345d4be
tags: ["nanostores", "read model", "derived state", "session management", "TypeScript interfaces", "fileread"]
timestamp: 2026-09-30T12:36:54.553937+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

The file defines the core session context used by the UI (bottom rail, context popups) to determine the current connection, user profile, and project scope. It acts as a derived state layer using nanostores to simplify consumer components.

## Facts
- session-context.ts provides a unified read model for gateway, profile, and project information.
- It uses nanostores (computed) to aggregate state from multiple stores: $connection, $connectionsRegistry, $gatewayState, $projectScope, $activeProjectId, $projectTree, $projectTreeLoading, and $projectsRpcAvailable.
- The SessionContext interface includes gateway (connectionId, label, mode, state), profile (string), and project (scopeId, activeId, label, loading, available, options).
- The module is a "read model" that owns no state itself, merely deriving values from canonical sources.

## Concepts
- nanostores
- read model
- derived state
- session management
- TypeScript interfaces

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.ts`

_Importance: 5 · Confidence: 1_
