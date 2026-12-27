---
type: file_write
title: Created session-context.ts read model aggregating gateway/profile/project stores
description: apps/desktop/src/store/session-context.ts
resource: agentmemory://observation/obs_muo2m5dv_154e1948a69f
tags: ["nanostores computed store", "session context read model", "React store aggregation", "file_write"]
timestamp: 2026-09-30T12:17:41.052721+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 6
confidence: 1
---
# Summary

A new reusable read model centralizes "who am I talking to, as whom, in which project" by composing existing nanostores without owning state. Consumers (bottom rail, context popup, future surfaces) can render without availability checks since fields degrade gracefully.

## Facts
- Defines SessionGatewayContext, SessionProjectOption, SessionProjectContext, SessionContext interfaces
- Exports $sessionContext computed store combining $gatewayContext, $activeGatewayProfile, $projectContext
- $gatewayContext derives connectionId, label, mode, state from $connection, $connectionsRegistry, $gatewayState
- $projectContext derives scopeId, activeId, label, loading, available, options from $projectScope, $activeProjectId, $projectTree, $projectTreeLoading, $projectsRpcAvailable
- Profile defaults to 'default' when unset; all fields degrade to null/empty during boot/legacy backends

## Concepts
- nanostores computed store
- session context read model
- React store aggregation

## Files
- `apps/desktop/src/store/session-context.ts`

_Importance: 6 · Confidence: 1_
