---
type: CommandRun
title: Inspected gateway state and connection registry usage in desktop app
description: Ran sed and grep in ~/.hermes/hermes-agent/apps/desktop to review src/store/gateway.ts and src/store/connections.ts
resource: agentmemory://observation/obs_muo1em0k_6de860b94d36
tags: ["Zustand/atom state management with HMR resilience", "Gateway registry", "Connection registry", "Lazy initialization pattern", "commandrun"]
timestamp: 2026-09-30T11:43:49.746430+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read gateway store code to understand how registry state survives hot module replacement via lazy initialization and stable atom re-exports, then confirmed connections.ts delegates to a shared $connectionsRegistry from connection-registry-state. This reveals the pattern for persisting gateway and connection registry state across HMR reloads.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- src/store/gateway.ts lines 300-345 show gatewayState() with lazy initialization of reauthFailures, dialFailures, turnLeases, turnLeaseReleaseTimers, openedSecondaryScopes, and reactivatingScopes maps/sets for HMR resilience
- gateway.ts re-exports stable atoms $gateway and $activeGatewayRoute from module-level g so hot reloads preserve subscriber bindings
- configureGatewayRegistry(cfg: RegistryConfig) sets g.config synchronously
- src/store/connections.ts imports $connectionsRegistry from '@/store/connection-registry-state' and re-exports it; used at lines 66, 130, 272, 306, 341 for registry get/set operations

## Concepts
- Zustand/atom state management with HMR resilience
- Gateway registry
- Connection registry
- Lazy initialization pattern

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/gateway.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
