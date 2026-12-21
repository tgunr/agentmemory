---
type: FileRead
title: Read sessions.js session rendering and SSE logic
description: offset 5600, limit 200 lines from static/sessions.js
resource: agentmemory://observation/obs_ms88jr8t_b688d1b0513c
tags: ["session list rendering", "scope matching", "SSE / polling fallback", "request deduplication queue", "JavaScript", "fileread"]
timestamp: 2026-07-31T01:00:03.621301+00:00
source: agentmemory
session_id: 01ee7c61f99f
importance: 2
confidence: 1
---
# Summary

Read a slice of sessions.js covering session list cache rendering, scope-change handling, concurrent project/session payload loading, request deduplication queue, and real-time gateway SSE/polling setup. This reveals how the frontend synchronizes agent sessions and recovers from failed API fetches.

## Facts
- File read: /Users/davec/hermes-webui/static/sessions.js
- Lines 5600-5618: scope matching logic clears _sessionListSkeletonActive and either renders from cache or resets session state on scope mismatch
- Lines 5621-5636: _loadSidebarSessionListPayload fetches /api/projects and /api/sessions concurrently
- Lines 5638-5667: _drainRenderSessionListQueue and renderSessionList implement in-flight deduplication and request queueing for session list refreshes
- Lines 5669-5689: Gateway session SSE initialization with fallback polling at 30s intervals and session time refresh at 60s

## Concepts
- session list rendering
- scope matching
- SSE / polling fallback
- request deduplication queue
- JavaScript

## Files
- `/Users/davec/hermes-webui/static/sessions.js`

_Importance: 2 · Confidence: 1_
