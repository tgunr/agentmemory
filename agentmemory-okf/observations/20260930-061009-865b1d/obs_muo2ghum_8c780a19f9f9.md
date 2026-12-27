---
type: CommandRun
title: Inspect active connection and gateway connectionId APIs
description: Terminal grep across desktop store files and global type declarations
resource: agentmemory://observation/obs_muo2ghum_8c780a19f9f9
tags: ["SolidJS store computed", "connectionId", "gateway profile", "registry-scoped backend resolution", "legacy getConnection fallback", "commandrun"]
timestamp: 2026-09-30T12:13:17.273245+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

The search confirmed the active connection ID is exposed as a Solid-style computed store value in connections.ts and is used to coordinate profile-scoped queries and restore/selection logic. It also confirmed that backend calls can be resolved by connectionId and profile, with local/empty connection IDs falling back to the legacy getConnection path.

## Facts
- src/store/connections.ts:63 defines export const $activeConnectionId = computed($connection, connection => connection?.connectionId ?? null).
- src/store/connections.ts uses $activeConnectionId at lines 80, 97, 288, 292, 300, 352, and 354 for subscription and profile-scoped query invalidation logic.
- The grep for '^export const $connections' in src/store/connections.ts returned no matching output.
- src/global.d.ts:36-37 describes registry-scoped backend resolution: dial(connectionId, profile), where an empty/local connectionId delegates to the legacy getConnection path.
- src/global.d.ts:39 and :45 define connectionId as null or string, and :82 defines opts with connectionId, profile, and watch fields.
- src/global.d.ts:233 defines a callback payload containing connectionId and reason with values removed, saved, or updated.

## Concepts
- SolidJS store computed
- connectionId
- gateway profile
- registry-scoped backend resolution
- legacy getConnection fallback

## Files
- `src/store/connections.ts`
- `src/global.d.ts`

_Importance: 2 · Confidence: 1_
