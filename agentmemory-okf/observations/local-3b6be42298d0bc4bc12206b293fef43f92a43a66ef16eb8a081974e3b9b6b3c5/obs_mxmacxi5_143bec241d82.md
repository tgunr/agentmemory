---
type: FileRead
title: Read electron/main.ts lines 15130-15180: registry API dispatch and install ID resolver
description: Inspecting primaryBackendInstallId resolver and dispatchRegistryApiRequest claim-guarded flow
resource: agentmemory://observation/obs_mxmacxi5_143bec241d82
tags: ["claim-guarded coalescing", "registry API dispatch", "passive read deferral", "SSH tunnel bootstrap", "install ID resolver", "fileread"]
timestamp: 2026-12-13T20:18:02.525701+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Read a slice of the desktop Electron main process covering the primary backend install ID resolver and the registry API request dispatcher. The dispatcher claim-guards registry REST calls to avoid duplicate SSH tunnel/dashboard bootstrap, defers passive reads for unconfirmed-awake Cloud machines, and tags GET responses with session metadata.

## Facts
- File read: ~/.hermes/hermes-agent/apps/desktop/electron/main.ts, lines 15130-15180
- primaryBackendInstallId = createPrimaryInstallIdResolver({ resolve: () => globalRemoteSessions.aggregateBackend(), status: descriptor => fetchJsonForBackend(descriptor, '/api/status', { timeoutMs: 2_000 }), ttlMs: INSTALL_ID_TTL_MS, negativeTtlMs: INSTALL_ID_NEGATIVE_TTL_MS })
- dispatchRegistryApiRequest(request, registryConnectionId, routeProfile = request?.profile, requestProfile = request?.profile) funnels registry-scoped REST calls through claim-guarded coalescing (#90812)
- Passive reads check hermesCloud.machines.shouldDeferRoster(row) and throw "Passive read: Cloud machine ... is not confirmed awake" when deferred
- Interactive (non-passive) calls use backendDialClaims.run with scope key `${backendScopeKey(registryConnectionId, routeProfile)}${authHost ? '#auth-host' : ''}`
- sendRegistryApiRequest invoked with ensure/fetch/forget/pathFor callbacks; passive uses ensureRegistryBackend(..., { authHost, passive: true })
- After request, desktopProfilePreferences.afterProfileRequest(registryConnectionId, request, response, connection.mode) is called
- GET responses are passed through tagRegistrySessionResponse(requestPath, response, registryConnectionId); non-GET returns raw response
- registryConnectionKind(connectionId) function begins at end of excerpt

## Concepts
- claim-guarded coalescing
- registry API dispatch
- passive read deferral
- SSH tunnel bootstrap
- install ID resolver

## Files
- `~/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
