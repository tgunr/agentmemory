---
type: Search
title: Located session store atoms for loading and profile totals
description: Grep of session.ts in desktop app store
resource: agentmemory://observation/obs_ms6pb5p5_0f69f419fd67
tags: ["Jotai atoms", "session store", "updateAtom / Updater pattern", "React state management", "search"]
timestamp: 2026-07-29T23:13:43.572508+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 2
confidence: 1
---
# Summary

A grep of the desktop app's session store revealed Jotai-style atoms for session profile totals and session loading state, along with a setter helper for loading. This establishes the state variables and mutation pattern used in the session module.

## Facts
- Line 288: export const $sessionProfileTotals = atom<Record<string, number>>({})
- Line 289: export const $sessionsLoading = atom(true)
- Line 365: updateAtom($sessionProfileTotals, next) inside an updater
- Line 366: export const setSessionsLoading = (next: Updater<boolean>) => updateAtom($sessionsLoading, next)

## Concepts
- Jotai atoms
- session store
- updateAtom / Updater pattern
- React state management

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 2 · Confidence: 1_
