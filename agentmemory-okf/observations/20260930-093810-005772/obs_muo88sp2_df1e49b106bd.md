---
type: FileRead
title: Read session context store for desktop app
description: Inspected session-context.ts to understand the shared gateway, profile, and project read model.
resource: agentmemory://observation/obs_muo88sp2_df1e49b106bd
tags: ["nanostores computed", "TypeScript React store", "session context", "gateway connection registry", "project scope", "RPC availability", "desktop app architecture", "fileread"]
timestamp: 2026-09-30T14:55:15.779453+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

The file read established how the desktop app composes a single session-context read model from separate canonical stores for gateway, profile, and project state. This lets shared UI surfaces render without per-consumer availability checks by degrading fields to null, empty, or false. The read was useful for understanding the module architecture, but the truncated output means the remainder of the file is still unknown.

## Facts
- File defines a reusable read model for session context covering gateway identity, active profile, and project scope, intended for the bottom rail, context popup, and future surfaces.
- Exports SessionGatewayContext, SessionProjectOption, SessionProjectContext, and SessionContext interfaces.
- SessionGatewayContext includes connectionId, label, mode ('local' | 'remote' | null), and ConnectionState; label prefers the connections registry entry, then connection.remoteHost, and degrades to null before publish.
- SessionProjectContext includes scopeId, activeId, label, loading, available, and options; scopeId may be NO_PROJECT_ID for the Home bucket, activeId is the durable pointer for explicit p_<hex> projects, available is false when the backend predates the projects.* RPC surface, and options are flat id/label pickers in tree order.
- $gatewayContext is a nanostores computed from $connection, $connectionsRegistry, and $gatewayState and defaults state to 'idle'.
- $projectContext is a nanostores computed from $projectScope, $activeProjectId, $projectTree, $projectTreeLoading, and $projectsRpcAvailable; a non-array tree becomes an empty array, loading is true only when loading === true, and available is rpcAvailable !== false.
- Module owns no state; it imports computed from nanostores, useStore from @nanostores/react, and app stores for session, profile, project-scope, projects, connection-registry-state, and NO_PROJECT_ID from workspace-groups.
- Tool output was truncated after the project options mapping began, so the file tail was not captured.

## Concepts
- nanostores computed
- TypeScript React store
- session context
- gateway connection registry
- project scope
- RPC availability
- desktop app architecture

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.ts`

_Importance: 2 · Confidence: 1_
