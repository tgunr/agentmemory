---
type: Search
title: Search for compression references in agentmemory TypeScript files
description: Searched *.ts for "compression" under /Users/davec/MCP_Local/agentmemory
resource: agentmemory://observation/obs_mwutndxb_d9e616232753
tags: ["LLM compression", "zero-LLM compression", "compression_failed error", "telemetry counters", "search"]
timestamp: 2026-11-24T15:00:30.143012+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A code search for "compression" across the agentmemory TypeScript codebase revealed that LLM-based compression is disabled by default (version 0.8.8+), with a zero-LLM fallback preserving local-only processing. The codebase tracks compression via typed errors, cursor/pagination fields, model configuration, and telemetry counters for success, failure, and latency.

## Facts
- search_files returned 20 total matches across config.ts, types.ts, and telemetry/setup.ts
- config.ts lines 138-154 note background compression costs ~$5/35h on claude-sonnet-4 vs ~$0.46/35h on deepseek-v4-pro
- config.ts line 212 states agentmemory sends nothing to an LLM provider until one is chosen; zero-LLM is the default
- config.ts lines 589-591: per-observation LLM compression is OFF by default as of version 0.8.8, with a zero-LLM compression path for recall/search
- types.ts defines compression-related error types including "compression_failed" and states like "compression_pending", plus fields compression, compressionCursor, compressionModel
- telemetry/setup.ts tracks compressionSuccess, compressionFailure counters and compressionLatency histogram

## Concepts
- LLM compression
- zero-LLM compression
- compression_failed error
- telemetry counters

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`
- `/Users/davec/MCP_Local/agentmemory/src/types.ts`
- `/Users/davec/MCP_Local/agentmemory/src/telemetry/setup.ts`

_Importance: 5 · Confidence: 1_
