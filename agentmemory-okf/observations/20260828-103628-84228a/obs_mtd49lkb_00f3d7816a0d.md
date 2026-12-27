---
type: FileRead
title: Read connection-registry.ts: v2 multi-connection registry design
description: Electron-free helper module defining multi-connection registry for Hermes desktop app
resource: agentmemory://observation/obs_mtd49lkb_00f3d7816a0d
tags: ["multi-connection registry v2", "Electron-free helper module", "node --test unit testing", "connection normalization and quarantine", "route identity and StoredRoute", "IPC wiring and secret encryption ownership", "fileread"]
timestamp: 2026-08-28T15:38:44.456592+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 8
confidence: 1
---
# Summary

Reading connection-registry.ts revealed the architecture behind the desktop app's multi-connection registry v2. The module defines storage-shaped data models and invariants—required unique labels, a mandatory local connection, primary retargeting, and quarantining malformed entries—while deliberately excluding transport and OS-specific logic. This matters because these invariants govern how connections are identified, routed, and persisted across IPC and future pooling changes.

## Facts
- File is /Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts, a pure, electron-free module that is the v2 successor to the single global `mode` + `remote` block in connection.json.
- Registry stores a named list of agent SOURCES (local runtime, remote gateways, Hermes Cloud instances, SSH hosts) that are all registered at once; it is deliberately storage-shaped, not transport-shaped, since routing/pooling changes land separately.
- Design rules agreed with Teknium (Aug 2026): every connection requires a registry-unique `label` (device name) with case-insensitive uniqueness so `Homelab`/`homelab` cannot coexist; same-profile names disambiguate as @<profile>-<label-slug>, with the rule centralized in `agentHandle()`.
- Registry always contains exactly one `local` connection (app's own runtime), which cannot be removed and is the default primary; removing `primary` retargets to the local entry rather than leaving a dangling id.
- Exports include `REGISTRY_VERSION = 2`, `LOCAL_CONNECTION_ID = 'local'`, and `ConnectionKind` union of 'cloud' | 'local' | 'remote' | 'ssh'; 'cloud' is remote-shaped per `modeIsRemoteLike` but retains provenance for UI card rendering and skipping platform-managed instances in updates.
- `RegistryConnection` fields: id, kind, required label, optional url, authMode ('oauth'|'token'), opaque encrypted token envelope, optional headers (extra gateway headers such as Cloudflare Access, secret envelopes, additive and backward-compatible with older v2 registries), optional org (cloud portal slug/id), and ssh fields host/user/port/keyPath/remoteHermesPath/remoteProfile.
- Failed-normalization entries are quarantined via `QuarantinedRegistryEntry` (reason + raw entry) rather than dropped, preserving user data and re-persisting on every write so malformed entries never require deleting connections.json; there is an upper bound on quarantine entries, oldest-first within one load pass.
- Imports helpers from './connection-config' (hostLabelFromBaseUrl, modeIsRemoteLike, normalizeRemoteBaseUrl, normalizeRemoteHeaders, normalizeSshConfig, normAuthMode) and `matchingConnectionId`/type `StoredRoute` from './connection-route-identity'; main.ts wires the registry into IPC and owns file I/O plus secret encryption.
- Module is standalone (no `import 'electron'`) so it unit-tests with `node --test`, matching the pattern used by connection-config.ts and backend-probes.ts.

## Concepts
- multi-connection registry v2
- Electron-free helper module
- node --test unit testing
- connection normalization and quarantine
- route identity and StoredRoute
- IPC wiring and secret encryption ownership

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/connection-registry.ts`

_Importance: 8 · Confidence: 1_
