---
type: FileRead
title: Read session-list-actions hook lines 115-154
description: use-session-list-actions.ts messaging pagination and cron refresh
resource: agentmemory://observation/obs_mrylfggd_2d989f7584e2
tags: ["React hooks", "Session pagination", "Cron job refresh", "fileread"]
timestamp: 2026-07-24T07:02:56.258853+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

Read the middle portion of use-session-list-actions.ts, revealing how messaging sessions are paged per-platform and how cron jobs are refreshed. The hook uses useCallback for loadMoreMessagingForPlatform and refreshCronJobs, with non-fatal error handling for section loads.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts (237 lines total, 9813 bytes)
- Read offset 115, limit 40; showing lines 115-154, truncated, hint to continue at offset 155
- Messaging sessions updated when cron signature changes; truncated flag set if sessions length >= MESSAGING_SECTION_LIMIT
- loadMoreMessagingForPlatform pages a single platform independently, merges page via mergeSessionPage(prev.filter(inPlatform), incoming, sessionsToKeep()), sets platform total via Math.max(total, incoming.length)
- refreshCronJobs fetches jobs via getCronJobs() to surface new jobs after an agent turn; interval poll keeps next-run/state fresh
- Messaging section load failures are caught and non-fatal; sections stay empty/stale

## Concepts
- React hooks
- Session pagination
- Cron job refresh

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 3 · Confidence: 1_
