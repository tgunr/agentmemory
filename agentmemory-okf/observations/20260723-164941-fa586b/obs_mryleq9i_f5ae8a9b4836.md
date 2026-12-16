---
type: FileRead
title: Read hermes.ts session API functions
description: Examining session management and profile-aware API calls
resource: agentmemory://observation/obs_mryleq9i_f5ae8a9b4836
tags: ["API pagination", "profile-based routing", "session management", "Electron IPC/API bridge", "fileread"]
timestamp: 2026-07-24T07:02:22.317057+00:00
source: agentmemory
session_id: 20260723_164941_fa586b
importance: 4
confidence: 1
---
# Summary

The user read a portion of the hermes.ts file to understand how the desktop application interacts with the session API. This reveals the pattern of using profile-specific routing for mutations and lookups to ensure data consistency across remote and local backends.

## Facts
- listAllProfileSessions fetches paginated sessions from /api/profiles/sessions
- setSessionArchived uses a PATCH request to /api/sessions/${id} to toggle archived status
- searchSessions queries /api/sessions/search with a query parameter
- getSession retrieves a specific session by ID, optionally scoped to a profile
- Mutations require a profile ID to ensure Electron routes the request to the correct backend (remote pool vs local primary)

## Concepts
- API pagination
- profile-based routing
- session management
- Electron IPC/API bridge

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/hermes.ts`

_Importance: 4 · Confidence: 1_
