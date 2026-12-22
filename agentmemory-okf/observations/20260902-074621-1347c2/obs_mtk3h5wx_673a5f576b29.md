---
type: FileRead
title: Read cross-profile session probe logic in use-session-actions utils.ts
description: Lines 1499-1543 of /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
resource: agentmemory://observation/obs_mtk3h5wx_673a5f576b29
tags: ["Cross-profile session probing", "Multi-profile routing", "Session ownership contract", "fileread"]
timestamp: 2026-09-02T12:51:01.036468+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 5
confidence: 1
---
# Summary

Read a segment of utils.ts implementing multi-profile session resume logic. After the active profile is checked, the code iterates remaining profiles, probing each individually with getSession, treating the explicitly probed desktop profile as authoritative regardless of backend-stamped fields. This prevents session bleed across profiles (#67603) by ensuring recovery resume calls register on the correct backend rather than falling back to the launch-profile DB.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- Total lines: 1816; file size: 67425 bytes; truncated read showing lines 1499-1543
- Code probes each non-active profile by id via getSession(storedSessionId, profile), assigning session.profile = profile as authoritative ownership
- Upserts resolved session via upsertResolvedSession(session, storedSessionId) and returns on first hit; swallows misses to try next profile
- Comment references issue #67603 (second symptom) where a session bleeds between profiles when resumed without explicit profile routing
- Resolver routes through cache → active-backend → cross-profile ladder instead of cache-only lookup to avoid missing uncached session ids

## Concepts
- Cross-profile session probing
- Multi-profile routing
- Session ownership contract

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
