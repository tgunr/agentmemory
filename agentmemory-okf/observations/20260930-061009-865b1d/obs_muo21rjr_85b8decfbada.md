---
type: CommandRun
title: Inspected projects.ts imports and connections.ts exports
description: Hermes desktop app state store files
resource: agentmemory://observation/obs_muo21rjr_85b8decfbada
tags: ["nanostores", "JSON-RPC", "desktop app state management", "per-profile projects", "commandrun"]
timestamp: 2026-09-30T12:01:49.998546+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

The agent read the top of projects.ts to understand project state imports and grep'd connections.ts for its public API surface. This reveals the desktop renderer uses nanostores atoms as a cached view of gateway-backed per-profile projects, and connections.ts exposes connection registry management and selection functions.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- src/store/projects.ts lines 1-56: imports nanostores atom/computed, @tanstack/react-query replaceEqualDeep, and many @/store modules (gateway, profile, session, layout, notifications, project-scope, session-removal, file-actions)
- projects.ts comment: first-class per-profile Projects state served by live gateway's projects.* JSON-RPC methods wrapping per-profile projects.db; sidebar groups sessions by project folder membership
- src/store/connections.ts exports include $activeConnectionId, $hasMultipleConnections, $pendingConnectionId, setConnectionsRegistry, refreshConnectionsRegistry, initializeConnectionsRegistry, selectConnection, and SelectConnectionOptions interface

## Concepts
- nanostores
- JSON-RPC
- desktop app state management
- per-profile projects

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 3 · Confidence: 1_
