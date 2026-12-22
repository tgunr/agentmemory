---
type: CommandRun
title: Parallel chunking test fails: result.success is false
description: npx vitest run test/summarize.test.ts -t "chunks run in parallel batches"
resource: agentmemory://observation/obs_mrxhv9l5_75caf29ab587
tags: ["vitest", "chunking concurrency", "SUMMARIZE_CHUNK_CONCURRENCY", "test failure", "commandrun"]
timestamp: 2026-07-23T12:35:29.220205+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 5
confidence: 1
---
# Summary

A vitest run targeting the parallel batching chunking test failed because the handler returned result.success as false instead of the expected true. The test verifies that chunks run in parallel according to SUMMARIZE_CHUNK_CONCURRENCY with a concurrency limit of 2. This indicates a regression or bug in the chunking/concurrency logic in the summarize module.

## Facts
- Test "chunks run in parallel batches according to SUMMARIZE_CHUNK_CONCURRENCY" failed at test/summarize.test.ts:412:28
- AssertionError: expected false to be true (Object.is equality); expect(result.success).toBe(true) received false
- Test context: sessionId "ses_par", 4 chunks at concurrency 2, max 2 in flight at once; reduce is a single call
- Test run results: 1 failed, 1 passed, 22 skipped (24 total); duration 182ms

## Concepts
- vitest
- chunking concurrency
- SUMMARIZE_CHUNK_CONCURRENCY
- test failure

## Files
- `test/summarize.test.ts`

_Importance: 5 · Confidence: 1_
