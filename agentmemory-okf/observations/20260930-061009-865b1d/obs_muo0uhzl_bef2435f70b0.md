---
type: FileRead
title: Read connections state management file
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts
resource: agentmemory://observation/obs_muo0uhzl_bef2435f70b0
tags: ["nanostores state management", "connection state management", "desktop application", "プロファイル切り替え / profile switching", "fileread"]
timestamp: 2026-09-30T11:28:11.406697+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Read the connections.ts store file which manages desktop connection state using nanostores. The file handles profile switching, gateway switching, session tracking, and persists last-profile-per-connection to localStorage. It defines bounded timeouts for source switch operations to prevent wedged states from blocking UI interactions.

## Facts
- File uses nanostores (atom, computed) for reactive state management
- Defines timeout constants: SWITCH_COMMIT_TIMEOUT_MS=20000, SWITCH_REMEMBER_TIMEOUT_MS=5000, REGISTRY_READ_TIMEOUT_MS=5000
- BOOT_DESCRIPTOR_WAIT_TIMEOUT_MS shares BACKEND_BOOT_WAIT_TIMEOUT_MS from with-timeout.ts
- Storage key 'hermes.desktop.lastProfileByConnection' persists last profile per connection
- State atoms: $lastProfileByConnection, $pendingConnectionId; computed: $activeConnectionId, $hasMultipleConnections
- Imports from connection-registry-state, default-profile, gateway-switch, profile, session, windows stores
- Comment references issue #93454 about wedged source switches swallowing clicks

## Concepts
- nanostores state management
- connection state management
- desktop application
- プロファイル切り替え / profile switching

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/connections.ts`

_Importance: 3 · Confidence: 1_
