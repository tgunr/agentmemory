---
type: CommandRun
title: Inspect old Electron registry agent enumeration and profile listing
description: Terminal search of /tmp/old-electron-main.mjs for implementation details
resource: agentmemory://observation/obs_mvuh8tm6_2437312bc21d
tags: ["Electron main process", "registry agent enumeration", "roster enumeration timeout", "SSH on-demand profiles", "backend dial claims", "profile API fetch", "WebSocket gateway probe", "commandrun"]
timestamp: 2026-10-30T04:33:32.907362+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The terminal command recovered key structure of the old Electron main process registry enumeration and profile retrieval. It shows on-demand SSH/local behavior, timeout guarding, backend dial claims, and roster API calls, which is useful for understanding or porting the implementation.

## Facts
- Inspected /tmp/old-electron-main.mjs by reading it in Python and searching for enumerateRegistryAgentSources and profiles.list.
- enumerateRegistryAgentSources defaults registry to readDesktopConnectionsRegistry and wraps work in withoutInteractiveOauthLogin, using Promise.all over registry.connections.
- Enumeration is race-protected with a timer that rejects Error("roster enumeration timed out"), cleaned up in finally.
- SSH connections call probeSshProfileInventory and return profiles null with error connect-on-demand and installId from connectionInstallIds.get(connection.id)?.id.
- Local connections resolve resolveRegistryLocalRoute("default", { globalRemote: globalRemoteActive(), profileRemoteOverride: Boolean(profileHasRemoteOverride(primaryProfileKey())) }); if shouldDeferLocalEnumeration(localRoute, backendPool.keys(), connection.id) is true, they return profiles null with error connect-on-demand.
- Other connections run backendDialClaims.run(backendScopeKey(connection.id, null), () => ensureRegistryBackend(connection.id, null)) under rosterSourceEnumerationTimeoutMs(connection), then fetchRosterSourceData using getJsonForBackend(descriptor, "/api/profiles", { timeoutMs: 8e3 }) and probeConnectionInstallId(connection.id, descriptor).
- Profile names are extracted from body.profiles as trimmed nonempty strings; profileMetadata is built with Object.fromEntries from body.profiles, but the output was truncated before the full mapping.
- The profiles.list context showed connection validation logic including decryptRemoteHeaders, non-oauth token checks, fetchConnectionStatus, rememberConnectionInstallId, resolveTestWsUrl, and probeGatewayWebSocket for /api/ws; output truncated at the SSH_INVENTORY_RETRY_MS assignment.

## Concepts
- Electron main process
- registry agent enumeration
- roster enumeration timeout
- SSH on-demand profiles
- backend dial claims
- profile API fetch
- WebSocket gateway probe

## Files
- `/tmp/old-electron-main.mjs`

_Importance: 5 · Confidence: 1_
