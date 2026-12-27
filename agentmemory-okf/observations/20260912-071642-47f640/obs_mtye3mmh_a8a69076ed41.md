---
type: Search
title: grep focusedStoredSessionId in session-states.ts
description: Searched session state store for focused session signal usages
resource: agentmemory://observation/obs_mtye3mmh_a8a69076ed41
tags: ["reactive state store", "computed signal", "session management", "search"]
timestamp: 2026-09-12T12:57:11.748519+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The agent ran grep to locate all usages of focusedStoredSessionId in the session-states store. Four matches were found: the signal is defined as a computed value at line 1900, used in a conditional at line 413, included in a derived-state dependency array at line 1946, and subscribed to via a listener at line 1975. This confirms it is a reactive signal tracking the currently focused stored session.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts
- Pattern searched: focusedStoredSessionId
- Line 413: conditional check if storedId !== $focusedStoredSessionId.get()
- Line 1900: export const $focusedStoredSessionId = computed(
- Line 1946: dependency array [$focusedStoredSessionId, $selectedStoredSessionId, $activeSessionId, $sessionTiles]
- Line 1975: $focusedStoredSessionId.listen(focused => {
- Command exit code: 0

## Concepts
- reactive state store
- computed signal
- session management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts`

_Importance: 3 · Confidence: 1_
