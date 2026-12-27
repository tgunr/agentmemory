---
type: FileRead
title: Read session-context.ts store module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.ts
resource: agentmemory://observation/obs_muo7qy8g_2bc48248a9a2
tags: ["nanostores computed stores", "session context read model", "fileread"]
timestamp: 2026-09-30T14:41:23.149377+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

Read the session-context.ts store module, which builds a unified read model for gateway, profile, and project context consumed by the bottom rail and context popup. The module derives computed nanostores from several canonical state sources and degrades fields to null/empty when upstream stores haven't published yet.

## Facts
- File defines SessionContext, SessionGatewayContext, SessionProjectContext, and SessionProjectOption TypeScript interfaces
- Uses nanostores computed() to derive $gatewayContext from $connection, $connectionsRegistry, and $gatewayState
- Uses nanostores computed() to derive $projectContext from $projectScope, $activeProjectId, $projectTree, $projectTreeLoading, and $projectsRpcAvailable
- Module owns no state; it is a read model combining canonical sources from session.ts, profile.ts, project-scope.ts, projects.ts, and connection-registry-state.ts
- File content was truncated after approximately line 98 in the tool output

## Concepts
- nanostores computed stores
- session context read model

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-context.ts`

_Importance: 3 · Confidence: 1_
