---
type: FileRead
title: Read use-session-list-actions.ts
description: Examining session list management and filtering logic
resource: agentmemory://observation/obs_mrylehtu_db9f7e01694c
tags: ["React hooks", "Session management", "Zustand store integration", "Session filtering logic", "fileread"]
timestamp: 2026-07-24T07:02:11.380716+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 5
confidence: 1
---
# Summary

The file defines the `useSessionListActions` hook, which is responsible for the sidebar's session lifecycle. It implements complex filtering logic to separate local sessions from messaging platform sessions and cron jobs.

## Facts
- The hook manages sidebar session fetching, paging, and categorization (recents, cron runs, and messaging platforms).
- SIDEBAR_EXCLUDED_SOURCES excludes 'cron', 'subagent', 'tool', and MESSAGING_SESSION_SOURCE_IDS to keep recents clean.
- MESSAGING_EXCLUDED_SOURCES excludes 'cron' and LOCAL_SESSION_SOURCE_IDS to isolate external platform conversations.
- sessionsToKeep function preserves in-flight sessions, pinned sessions, recently settled sessions, and finished sessions to prevent UI flickering/loss during aggregation.

## Concepts
- React hooks
- Session management
- Zustand store integration
- Session filtering logic

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 5 · Confidence: 1_
