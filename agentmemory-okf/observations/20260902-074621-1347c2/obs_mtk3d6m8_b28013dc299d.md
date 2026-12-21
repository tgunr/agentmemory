---
type: FileRead
title: Session resume logic read from utils.ts
description: Lines 918-1002 of use-session-actions/utils.ts
resource: agentmemory://observation/obs_mtk3d6m8_b28013dc299d
tags: ["Session resumption", "Multi-profile routing", "Profile ownership stamping", "Session not found handling (404)", "Cross-profile session probing", "fileread"]
timestamp: 2026-09-02T12:47:55.323010+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

Read session resume utility code that resolves a stored session ID across multiple profiles. The logic attempts a direct by-id lookup on the active backend, back-fills the active profile when older backends omit it, falls back to probing each other profile individually, and forgets dead session IDs that return 404 on all profiles to prevent repeated restore attempts.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Lines read: 918-1002 (truncated at end)
- Multi-profile detection: $profiles.get().length > 1 determines if cross-profile probing is needed
- Direct lookup: getSession(storedSessionId) on active backend; 404 means not on this profile
- Profile back-fill: session.profile defaults to normalizeProfileKey($activeGatewayProfile.get()) when omitted by older backends
- Cross-profile probing: iterates other profiles via getSession(storedSessionId, profile), stamping session.profile = profile on hit
- Session not found (404) handling: sets sessionNotFound flag; transient errors (network, 5xx) are not treated as not-found
- Dead session cleanup: if 404 on all profiles and the id matches remembered session, clears remembered session ID to prevent resume spam loops
- Caching: upsertResolvedSession(session, storedSessionId) is called before returning a resolved session

## Concepts
- Session resumption
- Multi-profile routing
- Profile ownership stamping
- Session not found handling (404)
- Cross-profile session probing

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
