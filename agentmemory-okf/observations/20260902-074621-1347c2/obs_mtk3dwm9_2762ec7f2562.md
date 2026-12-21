---
type: CommandRun
title: Fix remembered session id 404 handling in desktop app
description: git show 73679751db on hermes-agent repo
resource: agentmemory://observation/obs_mtk3dwm9_2762ec7f2562
tags: ["session management", "error handling", "bare catch block", "404 vs transient error", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-02T12:48:29.022668+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

The terminal command displayed a git commit fixing a bug in the Hermes desktop agent where a remembered last-session ID returning 404 was retried on every cold launch because all errors were swallowed in a bare catch block. The fix distinguishes real 404s from transient failures, evicting only dead IDs while preserving the remembered ID for transient errors. Two tests were added to verify both behaviors.

## Facts
- Commit 73679751db by Dave Carlton, dated Wed Aug 5 13:49:14 2026 -0500
- resolveStoredSession() previously swallowed all errors in a bare catch{}, making a deleted session (404) indistinguishable from transient network/5xx errors
- New helper isSessionNotFoundError distinguishes real 404s from transient failures
- Dead remembered session id is forgotten (set to null via setRememberedSessionId) only when it 404s on active profile and all others
- Transient non-404 errors do NOT evict the remembered id
- Two tests added: dead 404 id is forgotten; transient 500 id is preserved
- 2 files changed, 74 insertions, 4 deletions

## Concepts
- session management
- error handling
- bare catch block
- 404 vs transient error
- Hermes desktop app

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
