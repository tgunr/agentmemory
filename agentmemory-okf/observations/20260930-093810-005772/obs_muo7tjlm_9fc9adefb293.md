---
type: Search
title: Search exports in connections.ts
description: Scanning connections.ts for exported state and functions
resource: agentmemory://observation/obs_muo7tjlm_9fc9adefb293
tags: ["reactive state management", "atom", "computed property", "connection registry", "search"]
timestamp: 2026-09-30T14:43:24.151693+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

The search identifies the core exported API of the connections store, including reactive state (atoms/computeds) and orchestration functions for managing connection registries and selection logic.

## Facts
- Exports $connectionsRegistry from '@/store/connection-registry-state'
- $activeConnectionId is a computed property derived from $connection
- $hasMultipleConnections checks if registry connections length > 1
- $pendingConnectionId is an atom initialized to null
- Provides lifecycle functions: initializeConnectionsRegistry, refreshConnectionsRegistry, and selectConnection
- Includes _resetConnectionsForTests for test utility

## Concepts
- reactive state management
- atom
- computed property
- connection registry

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
