---
type: FileRead
title: gateway.ts openSecondary function (lines 434-509)
description: Secondary gateway connection opening logic in desktop store
resource: agentmemory://observation/obs_mtda484t_cf66a49e265c
tags: ["secondary gateway connection", "runtime binding invalidation", "IPC timeout guard", "dynamic import cycle avoidance", "fileread"]
timestamp: 2026-08-28T18:22:31.466142+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

Read a slice of gateway.ts covering openSecondary. The function handles reopening secondaries by first invalidating stale runtime bindings to avoid a race where eager route effects use old runtime ids, then connects via the desktop bridge with a timeout to prevent permanent hangs.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts, lines 434-509 (truncated)
- openSecondary(entry: Secondary) opens/reopens a secondary gateway connection via desktop bridge
- Reopening invalidates stored→runtime bindings via resetTileRuntimeBindings before connect publishes 'open', preventing stale runtime id use by eager route effects
- Dynamic imports session-states for reconcileBusyStatesOnReconnect and resetTileRuntimeBindings, and composer-status for resetBackgroundPollingGuard (cycle avoidance)
- Registry-scoped entries use desktop.getConnectionFor({connectionId, profile}); local/legacy use desktop.getConnection(profile)
- Both IPC round-trips are bounded by withTimeout(RECONNECT_ATTEMPT_TIMEOUT_MS) to avoid hanging connectPromise forever (issue #93454)
- reconcileBusyAfterOpen callback defers reconcileBusyStatesOnReconnect until after open

## Concepts
- secondary gateway connection
- runtime binding invalidation
- IPC timeout guard
- dynamic import cycle avoidance

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`

_Importance: 6 · Confidence: 1_
