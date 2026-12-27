---
type: FileRead
title: Read connections state store for desktop app
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts
resource: agentmemory://observation/obs_mtdam039_7d5d4fe07b3f
tags: ["nanostores state management", "desktop connection registry", "profile switching with timeouts", "localStorage persistence", "fileread"]
timestamp: 2026-08-28T18:36:20.849841+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Read the desktop connections store which orchestrates connection state, profile switching, and gateway agent lifecycle for the Hermes desktop app. The file enforces bounded timeouts on source switches to avoid wedged spinners and persists per-connection profile preferences locally while treating Electron as the authority for the registry and secrets.

## Facts
- File uses nanostores (atom, computed) for reactive state management
- Manages $activeConnectionId, $hasMultipleConnections, $pendingConnectionId, and $lastProfileByConnection stores
- Switch timeouts defined: SWITCH_DIAL_TIMEOUT_MS=20000, SWITCH_COMMIT_TIMEOUT_MS=20000, SWITCH_REMEMBER_TIMEOUT_MS=5000
- BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS shares BACKEND_BOOT_WAIT_TIMEOUT_MS to prevent drift between boot-class budgets
- Persists last profile per connection to localStorage key 'hermes.desktop.lastProfileByConnection'
- Imports from @/store/profile, @/store/connection-registry-state, @/store/gateway-switch, @/store/session, and @/lib/storage
- Exports $connectionsRegistry and $activeConnectionId for use by other modules

## Concepts
- nanostores state management
- desktop connection registry
- profile switching with timeouts
- localStorage persistence

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
