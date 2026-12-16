---
type: FileRead
title: Read sessions.ts API implementation
description: Inspecting session and sidebar session API functions
resource: agentmemory://observation/obs_mvwrjc9j_4dd926e6b198
tags: ["API fallback pattern", "batch endpoints", "TypeScript", "REST API", "fileread"]
timestamp: 2026-10-31T18:57:12.147199+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 4
confidence: 1
---
# Summary

The agent inspected the implementation of session-related API calls in `sessions.ts`. This reveals how the frontend handles session retrieval, sidebar listing, and graceful degradation for older backend versions.

## Facts
- The file contains `scanSessionPullRequests` which calls POST `/api/profiles/sessions/pull-requests` with session IDs.
- `listSidebarSessions` uses a batched endpoint `/api/profiles/sessions/sidebar` with URLSearchParams for filtering recents, cron, and messaging limits.
- The code implements a fallback mechanism (`listSidebarSessionsLegacy`) if the new batch endpoint is missing (detected via 404 error).
- Session results are processed with `stampActiveConnectionOwner`.

## Concepts
- API fallback pattern
- batch endpoints
- TypeScript
- REST API

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/api/sessions.ts`

_Importance: 4 · Confidence: 1_
