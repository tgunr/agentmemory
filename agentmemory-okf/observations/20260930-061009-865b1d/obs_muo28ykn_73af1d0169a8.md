---
type: CommandRun
title: Inspected session store and Electron connection registry architecture
description: Grepped src/store/session.ts, src/global.d.ts, and src/store/connection-registry-state.ts in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_muo28ykn_73af1d0169a8
tags: ["nanostores atom", "Electron desktop connection registry", "fail-closed routing", "legacy profile-only topology", "TypeScript interfaces", "remote connection mode", "commandrun"]
timestamp: 2026-09-30T12:07:25.697357+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The agent inspected how the desktop app models current connections and connection registries while investigating session/store behavior. Findings show $connection is a presentation atom, while the authoritative multi-connection topology lives in a registry atom with explicit fail-closed routing semantics when the registry bridge is present but not yet loaded.

## Facts
- src/store/session.ts line 951 exports const $connection = atom<HermesConnection | null>(null); line 40 comments that this is presentation-oriented and differs from the registry-published scope.
- workspaceCwdKey (line 330) defaults its connection param to $connection.get(), and line 400 branches on $connection.get()?.mode === 'remote'.
- src/global.d.ts line 1084 defines DesktopRegistryConnection with id, kind, required registry-unique label, optional url/authMode ('oauth' | 'token')/org/host/user/port/keyPath/remoteHermesPath/remoteProfile, tokenSet, tokenPreview, and names of stored extra gateway headers (e.g. Cloudflare Access).
- src/global.d.ts line 1111 defines DesktopConnectionsRegistry with version, primary (id owning the window/primary backend), launchMode ('last-used' | 'primary'), and the last successfully opened Sessions source for compatibility during rolling Electron updates.
- src/global.d.ts line 1127 defines DesktopRegistryConnectionInput; id is omitted on create because the main process mints it.
- src/store/connection-registry-state.ts exports $connectionsRegistry = atom<DesktopConnectionsRegistry | null>(null), registryConnectionKind(connectionId) looking up kind by id, and hasRegistryTopology().
- hasRegistryTopology() returns true when the registry is non-null or window.hermesDesktop?.connections?.list exists; the comment says the bridge exists before its async cache load and failed IPC should treat topology as registry so owner routing fails closed, with only an older Desktop lacking registry capability considered legacy profile-only.

## Concepts
- nanostores atom
- Electron desktop connection registry
- fail-closed routing
- legacy profile-only topology
- TypeScript interfaces
- remote connection mode

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/global.d.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/connection-registry-state.ts`

_Importance: 5 · Confidence: 1_
