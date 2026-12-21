---
type: FileRead
title: Chunked LLM summarization logic in summarize.ts
description: Partial read of agentmemory summarization implementation
resource: agentmemory://observation/obs_mrxhg3jt_e5cf93f625bd
tags: ["memory summarization", "chunked summarization", "LLM retry logic", "parallel batching", "XML parsing", "reduce merge", "fileread"]
timestamp: 2026-07-23T12:23:41.557663+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 6
confidence: 1
---
# Summary

The read exposed how agentmemory summarizes compressed observations for sessions. Small sessions use one LLM call while large sessions use concurrent chunked summarization with retries and a final reduce merge. This design affects summarization reliability, performance, and how failed chunks are handled.

## Facts
- summarizeChunkWithRetry calls provider.summarize with SUMMARY_SYSTEM and buildSummaryPrompt(chunk), then parses the result with parseSummaryXml using sessionId, project, and chunk.length.
- The chunk summarizer retries up to 2 attempts and returns null after parse or LLM failures, logging warnings with sessionId, chunk progress, attempt number, and error message.
- produceSummaryXml uses a single LLM call when compressed observations are at most the configured chunk size, returning mode single with one chunk.
- For larger inputs, observations are split into chunks of getChunkSize and processed in parallel batches sized by getChunkConcurrency, with results stored in a sparse array by chunk index to preserve chronological order.
- Null partials are counted as skipped; if skipped exceeds the floor of chunks.length times MAX_SKIP_RATIO, the function throws too_many_chunks_skipped, otherwise it logs a partial skip warning and prepares remaining summaries for a reduce merge.

## Concepts
- memory summarization
- chunked summarization
- LLM retry logic
- parallel batching
- XML parsing
- reduce merge

## Files
- `/Volumes/AI/agentmemory/src/functions/summarize.ts`

_Importance: 6 · Confidence: 1_
