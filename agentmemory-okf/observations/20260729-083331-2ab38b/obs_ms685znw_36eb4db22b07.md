---
type: Search
title: Searched cross-profile refresh and session-list polling references
description: ripgrep across wiring.tsx and use-session-list-actions.ts for refreshCrossProfile/CROSS_PROFILE/listAllProfileSessions/MESSAGING_POLL/visibilitychange
resource: agentmemory://observation/obs_ms685znw_36eb4db22b07
tags: ["cross-profile session sync", "listAllProfileSessions pagination", "sidebar session loading", "MESSAGING_POLL polling pattern", "visibilitychange event handling", "search"]
timestamp: 2026-07-29T15:13:49.001592+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

A targeted ripgrep was run to find whether cross-profile session refresh logic exists in the desktop wiring layer or the session list actions. Results showed the only relevant code is incremental listAllProfileSessions pagination in use-session-list-actions.ts, meaning cross-profile refresh/polling hooks are not implemented or named differently in those files. This matters before adding cross-profile sync logic, since the existing loading path already uses listAllProfileSessions with explicit source/scoping arguments.

## Facts
- grep ran from ~/.hermes/hermes-agent and returned only hits in apps/desktop/src/app/session/hooks/use-session-list-actions.ts; no matches for refreshCrossProfile, CROSS_PROFILE, MESSAGING_POLL, or visibilitychange in either file
- use-session-list-actions.ts imports { getCronJobs, listAllProfileSessions, listSidebarSessions, type SessionInfo } from '@/hermes'
- listAllProfileSessions is called with a 6-argument signature: (limit, page=1, 'exclude', 'recent', 'all', options), e.g. listAllProfileSessions(MESSAGING_SECTION_LIMIT, 1, 'exclude', 'recent', 'all', {...}) at line 84
- a second call passes loaded + SIDEBAR_SESSIONS_PAGE_SIZE as the limit at line 108, and a third at line 253 uses 'all' plus a key variable as the 5th positional arg
- line 169 contains a comment about using source-scoped slices instead of three separate listAllProfileSessions calls
- SIDEBAR_SESSIONS_PAGE_SIZE is a constant used for incremental loading in the session list hook

## Concepts
- cross-profile session sync
- listAllProfileSessions pagination
- sidebar session loading
- MESSAGING_POLL polling pattern
- visibilitychange event handling

## Files
- `apps/desktop/src/app/session/hooks/use-session-list-actions.ts`
- `apps/desktop/src/app/contrib/wiring.tsx`

_Importance: 5 · Confidence: 1_
