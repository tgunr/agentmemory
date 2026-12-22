---
type: CommandRun
title: Session persistence to localStorage in store/session.ts
description: Inspected setSelectedStoredSessionId and grep'd for writeJson/persistString/localStorage usage
resource: agentmemory://observation/obs_mtye5094_82e9e7c09cb6
tags: ["localStorage persistence", "session state management", "conversation lineage / unread state", "commandrun"]
timestamp: 2026-09-12T12:58:16.068697+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The command inspected session store code to determine how selected session state survives reloads. It found selection state plus UI preferences (model, provider, cwd, reasoning effort, last session/route) are persisted to localStorage via persistString/writeJson, and opening a session clears unread state across the whole conversation lineage family, not just the exact row.

## Facts
- setSelectedStoredSessionId updates $selectedStoredSessionId atom, then calls markSessionRead(id) and clearUnreadOnOpen(id) when a session id exists
- markSessionRead computes lineageAliases(storedSessionId, sessions), stores Date.now() into $lastReadAtBySessionId for every family id so re-clicking a visible session still clears its dot
- session.ts imports persistBoolean, persistString, readJson, storedBoolean, storedString, writeJson from '@/lib/storage'
- persistString writes LAST_SESSION_KEY (line 122), LAST_ROUTE_KEY (line 126), profile-scoped session/route keys (lines 143, 251), and model/provider/source/reasoning-effort/cwd keys (lines 1317-1396)
- writeJson is called at lines 908 and 1053 (SESSION_OWNER_HINTS_KEY); comment at line 294 references PR #37586 localStorage stickiness vs #37536 fix

## Concepts
- localStorage persistence
- session state management
- conversation lineage / unread state

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 5 · Confidence: 1_
