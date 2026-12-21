---
type: file_edit
title: Forget stale remembered session id when lookup 404s on all profiles
description: Patch to session resume resolution in desktop utils.ts
resource: agentmemory://observation/obs_msbx7njc_dc298b588982
tags: ["session resume", "cross-profile probe", "404 handling", "remembered session id", "transient error handling", "profile scoping", "file_edit"]
timestamp: 2026-08-02T14:53:47.870788+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 6
confidence: 1
---
# Summary

A patch to the session resume resolution logic now detects when a remembered session id 404s on the active profile and every other profile, and forgets it so cold starts stop re-requesting a purged session. Transient errors are explicitly excluded from eviction. The edit introduced a TypeScript error because `rememberedSessionProfile` is not defined or imported in this file.

## Facts
- File edited: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Added `let sessionNotFound = false` flag before the active-profile getSession call
- Both catch blocks (active profile and each cross-profile probe) now call isSessionNotFoundError(err) and set sessionNotFound = true only on genuine 404s
- Non-404 errors (network, 5xx) are treated as transient and must not evict the remembered session id
- After all profiles are probed, if sessionNotFound is true, rememberedSessionProfile($sessions.get(), storedSessionId, activeKey) is fetched and setRememberedSessionId(null, rememberedOwner) is called when it matches
- Goal: prevent repeated "Session not found" resume spam on cold start for purged sessions
- LSP error introduced: [699:29] Cannot find name 'rememberedSessionProfile' (TS2304)
- Warning: file was previously read with pagination; full re-read recommended before overwriting

## Concepts
- session resume
- cross-profile probe
- 404 handling
- remembered session id
- transient error handling
- profile scoping

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 6 · Confidence: 1_
