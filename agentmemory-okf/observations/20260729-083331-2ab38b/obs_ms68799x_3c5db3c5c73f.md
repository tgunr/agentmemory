---
type: FileRead
title: Read use-session-list-actions.ts session hook (lines 1-50 of 277)
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts
resource: agentmemory://observation/obs_ms68799x_3c5db3c5c73f
tags: ["React hooks", "Zustand store", "session management", "sidebar filtering", "fileread"]
timestamp: 2026-07-29T15:14:48.112267+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

Read the first 50 lines of use-session-list-actions.ts, a 277-line React hook file. The file manages session list actions including sidebar and messaging session filtering, with constants for excluded sources and a sessionsToKeep function that preserves working, pinned, and recently settled sessions across refreshes.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts
- File size: 12331 bytes, total lines: 277, read truncated at line 50
- Defines SIDEBAR_EXCLUDED_SOURCES = ['cron', 'subagent', 'tool', ...MESSAGING_SESSION_SOURCE_IDS]
- Defines MESSAGING_EXCLUDED_SOURCES = ['cron', ...LOCAL_SESSION_SOURCE_IDS]
- Defines sessionsToKeep(scope?) to preserve in-flight, pinned, working, and recently settled sessions
- Imports from Zustand stores: @/store/session, @/store/layout, @/store/profile, @/store/projects, @/store/cron, @/store/session-states
- Uses React useCallback and useRef hooks

## Concepts
- React hooks
- Zustand store
- session management
- sidebar filtering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-list-actions.ts`

_Importance: 5 · Confidence: 1_
