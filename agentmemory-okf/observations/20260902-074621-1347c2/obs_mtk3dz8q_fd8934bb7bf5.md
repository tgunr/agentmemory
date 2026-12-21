---
type: CommandRun
title: Git commit shows fix for session restore 404 handling
description: commit 73679751db in hermes-agent repo, file utils.ts
resource: agentmemory://observation/obs_mtk3dz8q_fd8934bb7bf5
tags: ["session restore error handling", "HTTP 404 vs transient error distinction", "remembered last-session id eviction", "commandrun"]
timestamp: 2026-09-02T12:48:32.420946+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

A git show command revealed commit 73679751db which fixes a bug where a deleted last-session id (404) was indistinguishable from transient errors because resolveStoredSession() swallowed all errors in a bare catch. The fix uses isSessionNotFoundError to detect genuine 404s and forgets the remembered session id only when the id is gone from every profile, preventing cold starts from re-404ing on phantom conversations while preserving the remembered id for transient failures.

## Facts
- Commit 73679751db by Dave Carlton, dated 2026-08-05, fixes desktop session restore
- resolveStoredSession() previously used bare catch{}, treating 404 and transient errors identically
- Fix distinguishes real 404 via isSessionNotFoundError() from transient network/5xx errors
- If id 404s on active profile AND all other profiles, remembered session id is evicted via setRememberedSessionId(null, owner)
- Transient (non-404) errors do NOT evict the remembered id
- Two tests added: dead 404 id forgotten; transient 500 id preserved
- Modified file: apps/desktop/src/app/session/hooks/use-session-actions/utils.ts

## Concepts
- session restore error handling
- HTTP 404 vs transient error distinction
- remembered last-session id eviction

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
