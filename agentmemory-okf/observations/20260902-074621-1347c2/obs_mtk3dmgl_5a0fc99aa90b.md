---
type: CommandRun
title: Traced SessionProfileRoute import and definition locations
description: Ran git show/grep in hermes-agent repo to map SessionProfileRoute usage
resource: agentmemory://observation/obs_mtk3dmgl_5a0fc99aa90b
tags: ["TypeScript type definition and import tracing", "session-request-router", "commandrun"]
timestamp: 2026-09-02T12:48:15.857453+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

Inspected the import block of use-session-actions/utils.ts and located where SessionProfileRoute is defined. The type is canonically defined in session-request-router.ts and imported by multiple files across the desktop app, which matters for any refactor touching session routing or profile types.

## Facts
- utils.ts imports SessionProfileRoute from '@/store/session-request-router' at line 36
- Canonical definition: export type SessionProfileRoute = SessionOwnerRoute at origin/main:apps/desktop/src/store/session-request-router.ts:27
- Local type alias SessionProfileRoute exists at origin/main:apps/desktop/src/app/session/hooks/use-session-actions/index.ts:107
- utils.ts re-exports sessionMatchesStoredId for session-actions/tile call sites
- Command ran in /Users/davec/.hermes/hermes-agent against origin/main branch

## Concepts
- TypeScript type definition and import tracing
- session-request-router

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`
- `apps/desktop/src/store/session-request-router.ts`
- `apps/desktop/src/app/session/hooks/use-session-actions/index.ts`

_Importance: 5 · Confidence: 1_
