---
type: CommandRun
title: Grep persistence and ackStoredSessionId usage in Hermes store
description: Searched session-states.ts and store/*.ts for persistence patterns and stored session id acknowledgment
resource: agentmemory://observation/obs_mtye3xgs_acc578064e4c
tags: ["session persistence", "per-profile tile persistence", "ackStoredSessionId", "runtime id vs stored id fallback", "commandrun"]
timestamp: 2026-09-12T12:57:25.798742+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The agent searched the Hermes desktop app store layer for persistence mechanisms and stored-session-id acknowledgment. It found that tiles are persisted per-profile via persistTiles(), and ackStoredSessionId() (defined in session-unread.ts) is wired to the $selectedStoredSessionId store listener to acknowledge stored session IDs during list refreshes. This clarifies how session state survives restarts and how persisted tile/runtime id fallback works.

## Facts
- persistTiles() function defined at session-states.ts:893
- ackStoredSessionId imported from './session-unread' at session-states.ts:66
- ackStoredSessionId called at session-states.ts:1431 and session-states.ts:1978
- ackStoredSessionId defined at session-unread.ts:271
- $selectedStoredSessionId.listen(id => ackStoredSessionId(id)) at session-unread.ts:580
- Tiles are persisted per profile (session-states.ts:756)
- Runtime ids are process-scoped and never trusted from persisted state (session-states.ts:883)

## Concepts
- session persistence
- per-profile tile persistence
- ackStoredSessionId
- runtime id vs stored id fallback

## Files
- `./store/session-states.ts`
- `./store/session-unread.ts`

_Importance: 5 · Confidence: 1_
