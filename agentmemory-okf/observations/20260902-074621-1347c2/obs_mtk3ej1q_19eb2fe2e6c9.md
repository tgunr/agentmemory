---
type: Search
title: Search found session profile resolution logic in utils.ts
description: Searched use-session-actions utils.ts for resolveStoredSession and profile iteration patterns
resource: agentmemory://observation/obs_mtk3ej1q_19eb2fe2e6c9
tags: ["session management", "profile resolution", "async function", "TypeScript", "search"]
timestamp: 2026-09-02T12:48:58.089052+00:00
source: agentmemory
session_id: 20260902_074621_1347c2
importance: 3
confidence: 1
---
# Summary

A file content search located the resolveStoredSession async function and related profile iteration logic in the session actions utility. The matches show session resolution computes an active key via normalizeProfileKey, iterates otherProfiles, and can return undefined, which is relevant for understanding how stored sessions are resolved in this desktop app.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts
- export async function resolveStoredSession found at line 1423
- const activeKey = normalizeProfileKey(...) found at line 1472
- for (const profile of otherProfiles) loop found at line 1498
- return undefined occurs at lines 1336 and 1516, closing braces at 1337 and 1517
- Multiline regex mode (-U) was enabled automatically due to \n in the pattern
- Total matches: 7 across the single file

## Concepts
- session management
- profile resolution
- async function
- TypeScript

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 3 · Confidence: 1_
