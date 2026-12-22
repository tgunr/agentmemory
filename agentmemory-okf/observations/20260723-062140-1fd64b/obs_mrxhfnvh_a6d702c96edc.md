---
type: FileRead
title: Session summarization chunking and retry logic in summarize.ts
description: Read /Volumes/AI/agentmemory/src/functions/summarize.ts lines 61-168
resource: agentmemory://observation/obs_mrxhfnvh_a6d702c96edc
tags: ["LLM chunked summarization", "parallel batch processing", "retry on parse failure", "memory provider", "fileread"]
timestamp: 2026-07-23T12:23:21.242259+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

Read the summarize.ts module revealing how memory observations are compressed into session summaries. For small sessions it makes a single LLM call; for large sessions it chunks observations, processes chunks in parallel batches with one retry, skips persistently failing chunks, and reduces surviving partials into a final summary while preserving chronological order through a sparse index array.

## Facts
- summarizeChunkWithRetry retries LLM summarize calls up to 2 attempts on parse failure or exception, returning null if both fail
- produceSummaryXml uses a single LLM call for sessions at or below chunkSize (legacy single mode)
- Larger sessions split observations into chunks of size getChunkSize() and process in parallel batches of size getChunkConcurrency()
- A sparse partialByIdx array preserves chunk-to-index ordering after parallel resolution
- Chunks that fail to parse after retry are skipped; if skipped exceeds MAX_SKIP_RATIO of total chunks, an error is thrown
- Remaining partial summaries are mapped back to original indices and merged via a reduce call

## Concepts
- LLM chunked summarization
- parallel batch processing
- retry on parse failure
- memory provider

## Files
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`

_Importance: 4 · Confidence: 1_
