---
type: FileRead
title: Read desktop connections store for profile switching
description: Read of apps/desktop/src/store/connections.ts lines 1-120 with truncation
resource: agentmemory://observation/obs_mtd87taf_216fb5ac1e61
tags: ["Nanostores atom and computed", "desktop connection registry", "profile switching and gateway switch", "timeout handling for source switches", "persisted string records", "Electron connection descriptors", "fileread"]
timestamp: 2026-08-28T17:29:19.620556+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The file shows desktop connection switching state management with bounded waits for spawn, ticket, handshake, or IPC failures to fail clicks instead of wedging a source. It also shows per-connection profile persistence intended to re-home a profile across machines without resetting to default.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts; read limit 120 from offset 1 and output truncated after approximately line 85.
- Module uses Nanostores atom and computed and imports connection registry storage helpers, timeout helpers, gateway-switch helpers, profile store helpers, and session connection state.
- Defines LAST_PROFILE_STORAGE_KEY as hermes.desktop.lastProfileByConnection and keeps a per-connection profile map as a local UI preference; Electron remains the authority for the connection registry and secrets.
- Sets SWITCH_DIAL_TIMEOUT_MS to 20000 ms, SWITCH_COMMIT_TIMEOUT_MS to 20000 ms, SWITCH_REMEMBER_TIMEOUT_MS to 5000 ms, and BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS to BACKEND_BOOT_WAIT_TIMEOUT_MS to bound source-switch awaits.
- Exports $connectionsRegistry and defines $activeConnectionId from the active connection connectionId or null and $hasMultipleConnections from whether the registry has more than one connection.
- Tracks $pendingConnectionId, pendingTarget, restoreAttempted, and switchRevision, and subscribes to persist the last-profile map.
- $activeConnectionProfile combines active connection id, active gateway profile, and connection data into connectionId, descriptorProfile, profile, and registryScoped, and subscribes to remember a profile only after Electron confirms the exact v2 descriptor for a registry-scoped source to avoid alias or stale startup mismatch.

## Concepts
- Nanostores atom and computed
- desktop connection registry
- profile switching and gateway switch
- timeout handling for source switches
- persisted string records
- Electron connection descriptors

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 5 · Confidence: 1_
