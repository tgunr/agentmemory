---
type: FileRead
title: Read desktop connections store with switch timeouts
description: Nanostores store for connection/profile switching and last-profile persistence
resource: agentmemory://observation/obs_mtd48gwe_4f6f79dd92cf
tags: ["Nanostores", "connection switching", "profile persistence", "timeout budgets", "Electron desktop", "profile normalization", "fileread"]
timestamp: 2026-08-28T15:37:51.754855+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 6
confidence: 1
---
# Summary

Read the desktop connections store that centralizes connection/profile switching and per-connection last-profile persistence. It uses Nanostores atoms and computeds with bounded timeouts for source switches and guards against stuck clicks and stale v1 aliases. This matters for reliable connection switching and local UI preferences in the desktop app.

## Facts
- File is /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts, a Nanostores store for desktop connections.
- Defines SWITCH_DIAL_TIMEOUT_MS and SWITCH_COMMIT_TIMEOUT_MS as 20_000 ms, SWITCH_REMEMBER_TIMEOUT_MS as 5_000 ms, and BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS as BACKEND_BOOT_WAIT_TIMEOUT_MS to keep boot and switch budgets aligned.
- Exports $connectionsRegistry from @/store/connection-registry-state; computes $activeConnectionId from $connection.connectionId or null, $hasMultipleConnections when the registry has more than one connection, and exposes $pendingConnectionId as an atom.
- Persists a per-connection last-profile map under key hermes.desktop.lastProfileByConnection using persistStringRecord and storedStringRecord; it is a local UI preference only, while Electron remains authority for the connection registry and secrets.
- $activeConnectionProfile is a computed value returning connectionId, descriptorProfile from normalizeProfileKey(connection?.profile), profile from normalizeProfileKey(profile), and registryScoped from connection?.registryScoped === true.
- Comments state every source-switch await is bounded so a wedged spawn, ticket mint, handshake, or IPC issue such as #93454 surfaces as a failed click instead of a spinner that swallows later clicks, and no barrier is left up or wipe left unpainted.
- The last-profile subscriber only remembers a source/profile pair after Electron confirms the exact v2 descriptor, rejecting client-side aliases such as work when the registered source profile is default and rejecting startup stale aliases.
- The read output was truncated after the start of the $activeConnectionProfile subscriber block, so later code is not captured.

## Concepts
- Nanostores
- connection switching
- profile persistence
- timeout budgets
- Electron desktop
- profile normalization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 6 · Confidence: 1_
