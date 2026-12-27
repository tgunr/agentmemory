---
type: Search
title: Locate connection display exports and connection state definitions
description: Searched across connection-display.ts, session.ts, connections.ts, and gateway.ts
resource: agentmemory://observation/obs_muo1uhyo_4791ff1f3b37
tags: ["connection state", "desktop app store", "nanostores atoms", "search"]
timestamp: 2026-09-30T11:56:10.989808+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Searched the desktop app's connection-related modules to map where connection display helpers, connection atoms, and the ConnectionState type live. The display helpers are in connection-display.ts; connection atoms ($activeConnectionId, $hasMultipleConnections, $pendingConnectionId) are in connections.ts; ConnectionState is defined in gateway.ts. No connection atoms were found in session.ts.

## Facts
- connection-display.ts exports CONNECTION_SEARCH_THRESHOLD (8), sortConnectionsForDisplay, connectionMatchesQuery, connectionEndpoint, connectionTooltip
- session.ts has no exported connection atoms matching the "^export const $" pattern
- connections.ts exports $activeConnectionId (computed from $connection), $hasMultipleConnections, $pendingConnectionId (atom), and SelectConnectionOptions interface
- ConnectionState type is defined in src/store/gateway.ts

## Concepts
- connection state
- desktop app store
- nanostores atoms

## Files
- `src/lib/connection-display.ts`
- `src/store/session.ts`
- `src/store/connections.ts`
- `src/store/gateway.ts`

_Importance: 3 · Confidence: 1_
