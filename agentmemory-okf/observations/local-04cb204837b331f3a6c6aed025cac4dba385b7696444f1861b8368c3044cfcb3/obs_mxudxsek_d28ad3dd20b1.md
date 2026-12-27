---
type: file_edit
title: Refactor retry smoke test to inject 429 via transport
description: tools/smoke-test.js — "live: 429 then success retries once with the same key"
resource: agentmemory://observation/obs_mxudxsek_d28ad3dd20b1
tags: ["retry logic", "429 rate limit", "smoke test", "file_edit"]
timestamp: 2026-12-19T12:20:23.948346+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 4
confidence: 1
---
# Summary

The retry smoke test was refactored so the 429 is injected at the transport layer on the first attempt rather than baked into the request URL. This better exercises the retry path: the request targets the plain mock URL and the transport simulates a 429 response before succeeding on the second call.

## Facts
- Request now built with plain mockUrl instead of mockUrl?status=429&retry_after=0
- Transport injects ?status=429&retry_after=0 on first call, uses plain config.url on second
- Still asserts response.status === 202 and calls === 2
- Patch succeeded with no lint errors

## Concepts
- retry logic
- 429 rate limit
- smoke test

## Files
- `/home/davec/.hermes/kanban/workspaces/t_910c8483/tools/smoke-test.js`

_Importance: 4 · Confidence: 1_
