---
type: CommandRun
title: Run summarize test suite
description: Executing vitest with debug filtering
resource: agentmemory://observation/obs_mshitb82_4103f6feb305
tags: ["TypeScript TypeError", "vitest", "SSR import errors", "parsing error retry logic", "commandrun"]
timestamp: 2026-08-06T12:57:21.164078+00:00
source: agentmemory
session_id: 20260806_075424_18b5b4
importance: 6
confidence: 0.9
---
# Summary

The test run for summarize.test.ts revealed two distinct issues: a broken logger implementation in maybeAutoSaveLesson and a failure in the chunk parsing logic within produceSummaryXml. These errors are causing failures during the summarization process.

## Facts
- TypeError: __vite_ssr_import_7__.logger.debug is not a function occurring at maybeAutoSaveLesson (/Volumes/AI/agentmemory/src/functions/summarize.ts:45:12)
- Error: too_many_chunks_skipped: 2/3 or 3/3 chunks failed to parse after retry at produceSummaryXml (/Volumes/AI/agentmemory/src/functions/summarize.ts:214:11)

## Concepts
- TypeScript TypeError
- vitest
- SSR import errors
- parsing error retry logic

## Files
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`
- `/Volumes/AI/agentmemory/test/summarize.test.ts`

_Importance: 6 · Confidence: 0.9_
