---
type: Search
title: Search for empty connections condition found only case-insensitive match
description: Search in connection-switcher.tsx for an exact zero-connection check
resource: agentmemory://observation/obs_muo8ckjs_57c42b417f8d
tags: ["connection switcher UI", "empty connections condition", "case-insensitive search", "search"]
timestamp: 2026-09-30T14:58:11.846006+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A content search in the chat sidebar connection switcher looked for an exact check for zero connections. No exact matches were found, but a case-insensitive match exists in the same file, so the actual condition may use different casing or formatting.

## Facts
- Exact pattern search for `connections\.length === 0` returned 0 matches.
- Search reported 1 case-insensitive match in 1 file, indicating the pattern casing may be wrong.
- Searched file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx

## Concepts
- connection switcher UI
- empty connections condition
- case-insensitive search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
