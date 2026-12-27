---
type: FileRead
title: Read connections.ts store module
description: Desktop app connection state management with nanostores
resource: agentmemory://observation/obs_mtd7b90j_c9e11d039ab5
tags: ["nanostores", "connection registry", "gateway switch", "profile management", "fileread"]
timestamp: 2026-08-28T17:04:00.353008+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Read the desktop connections store module which manages multi-connection state, profile remembering per source, and bounded gateway switches. The file defines timeout-guarded switch operations and persisted last-profile-by-connection mapping. Content was truncated mid-subscription logic.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts
- State library: nanostores (atom, computed)
- Imports from @/store: connection-registry-state, gateway-switch, profile, session
- Storage key: hermes.desktop.lastProfileByConnection (persisted string record)
- Switch timeouts: SWITCH_DIAL_TIMEOUT_MS=20000, SWITCH_COMMIT_TIMEOUT_MS=20000, SWITCH_REMEMBER_TIMEOUT_MS=5000
- BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS aliased from BACKEND_BOOT_WAIT_TIMEOUT_MS
- Exports $connectionsRegistry re-export and $activeConnectionId computed from $connection
- $hasMultipleConnections computed from registry connections length > 1
- $pendingConnectionId atom tracks pending switch target
- $activeConnectionProfile combines connectionId, descriptorProfile, profile, registryScoped
- Module-level state: pendingTarget, restoreAttempted, switchRevision
- Content truncated at line ~85

## Concepts
- nanostores
- connection registry
- gateway switch
- profile management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
