---
type: Search
title: Found attention session state helpers in desktop session store
description: Search in session.ts for setSessionAttention and attentionSessionIds
resource: agentmemory://observation/obs_mrylf2aa_60f2d747c961
tags: ["nanostores atom state", "session attention tracking", "blocking prompt indicator", "desktop session store", "search"]
timestamp: 2026-07-24T07:02:37.895935+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

A search located the attention-tracking API in the desktop app's session store: the $attentionSessionIds atom, its setter setAttentionSessionIds, and the setSessionAttention(sessionId, needsInput) helper. A nearby comment clarifies that $attentionSessionIds represents blocking prompts, separate from another indicator.

## Facts
- 4 matches found in apps/desktop/src/store/session.ts
- Line 491: `export const $attentionSessionIds = atom<string[]>([])` — atom holding IDs of sessions needing attention
- Line 492: `export const setAttentionSessionIds = (next: Updater<string[]>) => updateAtom($attentionSessionIds, next)`
- Line 494: `export function setSessionAttention(sessionId: string | null | undefined, needsInput: boolean)`
- Line 502 comment indicates a separate indicator exists, distinct from $attentionSessionIds which is a *blocking* prompt
- Store uses nanostores-style atom + updateAtom helper pattern

## Concepts
- nanostores atom state
- session attention tracking
- blocking prompt indicator
- desktop session store

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
