---
type: CommandRun
title: Analyze test failure log
description: Parsing /tmp/hermes_verify_am_test.log for test failures and system warnings
resource: agentmemory://observation/obs_mruhvgx5_c3127a8fcc57
tags: ["test failure analysis", "BM25 index persistence", "vector index", "livez probe", "ECONNREFUSED", "InMemoryKV fallback", "commandrun"]
timestamp: 2026-07-21T10:12:20.198151+00:00
source: agentmemory
session_id: 20260719_031412_a3a58a
importance: 7
confidence: 1
---
# Summary

The test execution log reveals widespread failures in both functional tests and system stability. Specifically, the agentmemory component is experiencing critical persistence errors (BM25 index/vector manifest) and connectivity issues with its backend service, causing fallback to in-memory storage.

## Facts
- Total of 16 "FAIL" occurrences detected in the log.
- Multiple test files failed: viewer-session-id.test.ts, context-slots.test.ts, embedding-provider.test.ts, api-livez-flags.test.ts, and fetch-timeout.test.ts.
- Extensive agentmemory warnings regarding BM25 index persistence and manifest write failures (TIMEOUT, shard write failed, manifest backend unavailable).
- ECONNREFUSED errors on livez probe http://localhost:3111/agentmemory/livez.
- Agentmemory is falling back to local InMemoryKV due to proxy and probe failures.

## Concepts
- test failure analysis
- BM25 index persistence
- vector index
- livez probe
- ECONNREFUSED
- InMemoryKV fallback

## Files
- `/tmp/hermes_verify_am_test.log`
- `test/viewer-session-id.test.ts`
- `test/context-slots.test.ts`
- `test/embedding-provider.test.ts`
- `test/api-livez-flags.test.ts`
- `test/fetch-timeout.test.ts`
- `test/hermes-sessions.test.ts`

_Importance: 7 · Confidence: 1_
