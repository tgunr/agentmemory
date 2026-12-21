---
type: FileRead
title: Read connections.ts desktop store
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts
resource: agentmemory://observation/obs_muo0kjod_0d91e1a508b8
tags: ["nanostores state management", "desktop connections registry", "gateway switch coordination", "profile persistence", "Electron IPC timeout budgets", "fileread"]
timestamp: 2026-09-30T11:20:27.034089+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

Read the desktop connections store which manages connection state, profile restoration per connection, and gateway switch coordination using nanostores. It enforces bounded timeouts on source switches to avoid wedged spinners and persists last profile per connection in local storage. This is core multi-connection state logic for the Hermes desktop app.

## Facts
- File read via read_file tool with limit 120, offset 1
- Uses nanostores atom and computed for reactive state
- Constants: SWITCH_COMMIT_TIMEOUT_MS=20_000, SWITCH_REMEMBER_TIMEOUT_MS=5_000, REGISTRY_READ_TIMEOUT_MS=5_000, BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS=BACKEND_BOOT_WAIT_TIMEOUT_MS
- Exports $connectionsRegistry, $activeConnectionId, $hasMultipleConnections
- Atoms: $lastProfileByConnection (persisted to 'hermes.desktop.lastProfileByConnection'), $pendingConnectionId
- Computed $activeConnectionProfile derives from $activeConnectionId, $activeGatewayProfile, $connection
- References bug class #93454: wedged spawn/ticket mint/handshake/IPC must surface as failed click
- Imports span @/store/profile, @/store/gateway-switch, @/store/session, @/store/windows, @/lib/with-timeout

## Concepts
- nanostores state management
- desktop connections registry
- gateway switch coordination
- profile persistence
- Electron IPC timeout budgets

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
