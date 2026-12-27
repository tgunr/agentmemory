---
type: FileRead
title: Read Ollama 14B benchmark results
description: post_tool_call hook for reading /tmp/ollama_14b.json
resource: agentmemory://observation/obs_mtblx095_d51ddbdfede4
tags: ["LLM benchmarking", "Ollama model performance", "tokens per second", "time to first token", "peak RSS memory", "fileread"]
timestamp: 2026-08-27T14:17:17.703368+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

Read a JSON file containing Ollama 14B model benchmark results with three test cases covering coding, reasoning, and general explanation tasks. The data shows token generation speeds, total times, time-to-first-token, and peak memory usage (~15 GB RSS). This is routine telemetry data from an LLM performance evaluation.

## Facts
- File path: /tmp/ollama_14b.json
- File size: 782 bytes, 34 lines, not truncated
- Contains 3 benchmark entries: code (coding), reason (reasoning), explain (general)
- code test: 400 comp_tokens, 50.82s total, 7.87 tok/s, 15183.1 MB peak RSS
- reason test: 400 comp_tokens, 50.22s total, 7.96 tok/s, 15183.1 MB peak RSS
- explain test: ttft 46.552s, 400 comp_tokens, 49.87s total, 3.32s gen time, 120.49 tok/s, 15183.1 MB peak RSS
- Peak RSS memory consistently ~15.18 GB across all tests

## Concepts
- LLM benchmarking
- Ollama model performance
- tokens per second
- time to first token
- peak RSS memory

## Files
- `/tmp/ollama_14b.json`

_Importance: 3 · Confidence: 1_
