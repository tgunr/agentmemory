---
type: Search
title: Search for compression references in agentmemory src
description: search_files pattern "compression|compress" across *.ts files returned 20 matches
resource: agentmemory://observation/obs_mwutnx0x_2e6309bff71f
tags: ["memory compression", "zero-LLM mode", "LLM cost optimization", "retry strategy", "telemetry metrics", "agentmemory", "TypeScript source search", "search"]
timestamp: 2026-11-24T15:00:54.897363+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

Located all compression-related code in the agentmemory TypeScript source. The matches show a cost-aware design: LLM compression is opt-in by default (off since 0.8.8) with a zero-LLM fallback, per-model cost warnings, retry logic for provider compression, telemetry counters/histograms, and registered compress/flow-compress functions.

## Facts
- Search ran with path /Users/davec/MCP_Local/agentmemory/src, file_glob *.ts, limit 20, returning total_count 20 across config.ts, eval/self-correct.ts, telemetry/setup.ts, and index.ts
- config.ts comments state background compression costs ~$5/35h on claude-sonnet-4 vs ~$0.46/35h on deepseek-v4-pro for the same compression workload
- config.ts line 589 notes per-observation LLM compression is OFF by default as of 0.8.8, falling back to zero-LLM compression so recall/search still works
- config.ts warns when a costly model is chosen and prompts the user to add AGENTMEMORY_LLM_PROVIDER to enable LLM summaries/compression
- eval/self-correct.ts defines compressWithRetry<T>, which calls provider.compress(systemPrompt, userPrompt) and retries on failure
- telemetry/setup.ts registers compressionSuccess and compressionFailure counters and a compressionLatency histogram (compression.success, compression.failure, compression.latency_ms)
- index.ts imports registerCompressFunction from ./functions/compress.js and registerFlowCompressFunction from ./functions/flow-compress.js

## Concepts
- memory compression
- zero-LLM mode
- LLM cost optimization
- retry strategy
- telemetry metrics
- agentmemory
- TypeScript source search

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`
- `/Users/davec/MCP_Local/agentmemory/src/eval/self-correct.ts`
- `/Users/davec/MCP_Local/agentmemory/src/telemetry/setup.ts`
- `/Users/davec/MCP_Local/agentmemory/src/index.ts`

_Importance: 3 · Confidence: 1_
