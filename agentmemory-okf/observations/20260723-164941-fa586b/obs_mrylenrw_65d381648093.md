---
type: Search
title: Search for profile session functions and API endpoints
description: Locating session management logic in hermes.ts
resource: agentmemory://observation/obs_mrylenrw_65d381648093
tags: ["API endpoint", "profile sessions", "pagination", "search"]
timestamp: 2026-07-24T07:02:19.092460+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 3
confidence: 1
---
# Summary

The search identified the implementation of profile session listing within the desktop application. This confirms where the client-side logic interacts with the sessions API endpoint.

## Facts
- Found function `listAllProfileSessions` at line 231 in /Users/davec/.hermes/hermes-agent/apps/desktop/src/hermes.ts
- Found API endpoint template `/api/profiles/sessions` at line 247
- The endpoint uses query parameters: `limit`, `offset`, and `min_messages`

## Concepts
- API endpoint
- profile sessions
- pagination

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/hermes.ts`

_Importance: 3 · Confidence: 1_
