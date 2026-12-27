---
type: Search
title: Search connections store exports and functions
description: Grep of src/store/connections.ts for connection-related exports
resource: agentmemory://observation/obs_mtda2quk_3c37d4e15e1e
tags: ["nanostores", "state management", "connection registry", "search"]
timestamp: 2026-08-28T18:21:22.408797+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 2
confidence: 1
---
# Summary

Searched the desktop connections store to locate key exports and async functions, particularly selectConnection and related registry management utilities. Results show a nanostores-based state management module with computed atoms and async connection selection/initialization flows.

## Facts
- File: src/store/connections.ts in apps/desktop
- $activeConnectionId computed from $connection at line 47
- $hasMultipleConnections computed at line 49
- $pendingConnectionId atom at line 59
- _resetConnectionsForTests at line 95
- setConnectionsRegistry at line 103
- refreshConnectionsRegistry async at line 108
- rememberConnection async at line 121
- initializeConnectionsRegistry async at line 191, calls selectConnection(preferredId) at line 233
- selectConnection async at line 269 with SelectConnectionOptions

## Concepts
- nanostores
- state management
- connection registry

## Files
- `src/store/connections.ts`

_Importance: 2 · Confidence: 1_
