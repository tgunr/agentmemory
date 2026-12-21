---
type: FileRead
title: Read machine-versions store for per-machine Hermes version tracking
description: Nanostores-based cache of each saved machine's Hermes version, probed via its own backend
resource: agentmemory://observation/obs_mxm9k6ua_646d4c750f84
tags: ["nanostores state store", "per-machine version tracking", "per-connection REST routing", "Hermes update check", "Hermes Cloud machines", "tri-state status model", "desktop app store", "fileread"]
timestamp: 2026-12-13T19:55:41.602686+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Read the desktop app's machine-versions nanostore, which caches each saved machine's Hermes version as reported by that machine's own backend over per-connection REST routing. The store encodes deliberate tri-state semantics (checking/unknown/known) so unreachable machines never appear up to date, and it distinguishes Cloud-managed machines and offline/no-self-update cases from normal behind/up-to-date states.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/machine-versions.ts
- Backend is the authority for a machine's version and behind-status via /api/hermes/update/check, probed through per-connection REST routing using checkHermesUpdate with an explicit owner; the store only caches answers.
- A machine that does not answer after a bounded number of tries reads 'unknown', never 'up to date'.
- Imports: isHermesCloudUrl from @hermes/shared; computed, map, ReadableAtom from nanostores; checkHermesUpdate from @/api/system; types DesktopRegistryConnection and DesktopUpdateStatus from @/global; shortVersion from @/lib/version-label; $connectionsRegistry from @/store/connection-registry-state; $connectionSockets (ConnectionSocketState) from @/store/connection-sockets; mapBackendCheck from @/store/updates-backend-check; cloudMachineLink from ../../electron/cloud-machines-types; connectionTargetKey from ../../electron/connection-target.
- Type MachineVersion is a union: {state:'checking'} | {state:'unknown'} | {state:'known', behind, checked, cloud, current: null|string, target: null|string, updatable, viaApp?: true}.
- KnownMachineVersion = Extract<MachineVersion, { state: 'known' }>.
- Export $machineVersions = map<Partial<Record<string, MachineVersion>>>({}).
- isCloudMachineRow(row) returns true when row.kind === 'cloud', cloudMachineLink(row) is truthy, or row.url is a Hermes Cloud URL via isHermesCloudUrl.
- cleanVersion returns null for falsy or 'unknown' values, else shortVersion(value).
- machineVersionFrom(status: DesktopUpdateStatus, cloud: boolean): KnownMachineVersion computes waiting = (status.behind ?? 0) > 0 || Boolean(status.updateAvailable); behind = supported !== false && !error && !rollback && !held && waiting; checked = supported !== false && !error (output truncated after line 68).
- Semantics: 'behind' is never true for a rollback to older release; without a completed update check, a machine is neither behind nor up to date; Hermes Cloud replaces a machine's image itself so no in-app update is offered; viaApp marks this device's own updater answer.

## Concepts
- nanostores state store
- per-machine version tracking
- per-connection REST routing
- Hermes update check
- Hermes Cloud machines
- tri-state status model
- desktop app store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/machine-versions.ts`

_Importance: 3 · Confidence: 1_
