---
type: FileRead
title: Read session list actions hook
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts lines 250-277
resource: agentmemory://observation/obs_ms6871uk_b01ffa06c7e1
tags: ["React hooks", "session management", "pagination", "状態管理", "fileread"]
timestamp: 2026-07-29T15:14:38.488683+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

Read the tail end of use-session-list-actions.ts, showing the loadMoreSessionsForProfile implementation that paginates profile sessions, merges them into existing state, and tracks truncation. The hook exposes several session refresh/load functions for the desktop app sidebar.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts
- Lines read: 250-277 of 277 total lines; file size 12331 bytes
- Code filters sessions by normalized profile key via inKey(s) helper
- Calls listAllProfileSessions with pagination: loaded + SIDEBAR_SESSIONS_PAGE_SIZE, page 1, exclude mode, recent sort, key, and SIDEBAR_EXCLUDED_SOURCES
- Merges fetched sessions into state using sessionsToKeep(key) and mergeSessionPage(prev.filter(inKey), result.sessions, keep)
- Sets truncated flag when result.sessions.length >= loaded + SIDEBAR_SESSIONS_PAGE_SIZE, indicating more sessions on disk
- Hook returns: loadMoreMessagingForPlatform, loadMoreSessions, loadMoreSessionsForProfile, refreshCronJobs, refreshMessagingSessions, refreshSessions

## Concepts
- React hooks
- session management
- pagination
- 状態管理

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 2 · Confidence: 1_
