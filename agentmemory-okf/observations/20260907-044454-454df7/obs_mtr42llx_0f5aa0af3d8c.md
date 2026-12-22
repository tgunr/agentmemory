---
type: file_edit
title: Add retry logic with backoff to appleFetch
description: server.js — /Users/davec/apple-music-add-all/server.js
resource: agentmemory://observation/obs_mtr42llx_0f5aa0af3d8c
tags: ["exponential backoff", "HTTP 429 rate limiting", "retry logic", "Retry-After header", "file_edit"]
timestamp: 2026-09-07T10:42:04.381492+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

The appleFetch helper in server.js was rewritten to wrap the fetch call in a retry loop. On status 429 it waits using Retry-After or exponential backoff with jitter and retries up to 5 times before throwing. This makes the Apple Music client more resilient to rate limiting.

## Facts
- Modified appleFetch function to retry on HTTP 429 rate-limited responses
- Max 5 attempts with exponential backoff plus jitter, capped at 15000ms
- Honors Retry-After header when present; falls back to 1000 * 2^attempt + random jitter
- Throws a 429 error if all retries are exhausted
- Lint status: ok; warning indicates file was not read before editing

## Concepts
- exponential backoff
- HTTP 429 rate limiting
- retry logic
- Retry-After header

## Files
- `/Users/davec/apple-music-add-all/server.js`

_Importance: 5 · Confidence: 1_
