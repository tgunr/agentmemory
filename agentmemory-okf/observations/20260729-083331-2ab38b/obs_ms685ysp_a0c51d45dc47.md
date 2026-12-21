---
type: Search
title: Search unread-finished session atom usage
description: Ripgrep in Hermes Agent desktop session store files
resource: agentmemory://observation/obs_ms685ysp_a0c51d45dc47
tags: ["unread session tracking", "Jotai atom", "desktop store state", "session id filtering", "search"]
timestamp: 2026-07-29T15:13:47.878007+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

A ripgrep search was run in ~/.hermes/hermes-agent to locate unread-finished session tracking in the desktop store files. Results show an atom-backed list that can remove a session id or append a stored id. This identifies the main code locations for unread-finished session state in the desktop app.

## Facts
- Command searched for $unreadFinishedSessionIds, clearUnread, setUnread, and unreadFinished in apps/desktop/src/store/session.ts and apps/desktop/src/store/session-states.ts.
- apps/desktop/src/store/session.ts:434 exports $unreadFinishedSessionIds as atom<string[]>([]).
- apps/desktop/src/store/session.ts:441-442 checks whether an id is included and, if so, sets the atom to a filtered array excluding that id.
- apps/desktop/src/store/session-states.ts:38 references $unreadFinishedSessionIds.
- apps/desktop/src/store/session-states.ts:176-179 reads the current atom value into cur and sets a new array spreading cur plus storedId.
- The returned matches only involve $unreadFinishedSessionIds; no visible hits for clearUnread, setUnread, or unreadFinished.

## Concepts
- unread session tracking
- Jotai atom
- desktop store state
- session id filtering

## Files
- `apps/desktop/src/store/session.ts`
- `apps/desktop/src/store/session-states.ts`

_Importance: 2 · Confidence: 1_
