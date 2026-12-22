---
type: file_edit
title: Forget remembered session ID on genuine 404 across profiles
description: Patch in use-session-actions/utils.ts tracks 404s and clears the stale remembered session ID
resource: agentmemory://observation/obs_mtk3hl0h_eb8ce2aa89b1
tags: ["session resolution", "remembered session ID", "404 error handling", "profile fallback", "TypeScript path aliases", "file_edit"]
timestamp: 2026-09-02T12:51:20.606677+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

Patched session resolution so a genuine 404 during per-profile lookup sets a sessionNotFound flag, and after all profiles are tried the remembered session ID is cleared only when it matches. This prevents re-probing a dead remembered session ID forever on every launch. The reported TS2307 errors appear to be pre-existing path-alias resolution issues in lint rather than caused by this patch.

## Facts
- The catch block in /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts now captures err and calls isSessionNotFoundError(err), setting sessionNotFound = true when a profile does not contain the session.
- After the profile loop, if sessionNotFound is true, the code resolves rememberedSessionProfile(storedSessionId) and only calls setRememberedSessionId(null, rememberedProfile) when getRememberedSessionId(rememberedProfile) equals storedSessionId.
- The change is around line 1521 and adds comments explaining that a remembered ID absent from every profile should be forgotten instead of re-probed on each launch.
- Lint reported status ok but emitted TS2307 errors for many @/ alias imports, including '@/components/assistant-ui/reference-kinds' and '@/store/session', indicating the lint setup cannot resolve path aliases.

## Concepts
- session resolution
- remembered session ID
- 404 error handling
- profile fallback
- TypeScript path aliases

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
