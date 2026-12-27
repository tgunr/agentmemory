---
type: file_write
title: Benchmark script for Kilo/OpenRouter LLM models
description: Wrote /tmp/bench.py to compare candidate models on a semantic extraction prompt
resource: agentmemory://observation/obs_mrton0yj_81b24a2b8577
tags: ["LLM benchmarking", "OpenRouter API", "model comparison", "semantic fact extraction", "file_write"]
timestamp: 2026-07-20T20:33:57.399224+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A benchmark script was written to /tmp/bench.py to compare multiple LLM models routed through Kilo/OpenRouter on a semantic extraction task. It reads credentials and prompt from known files, sends identical requests to each candidate, and prints timing, output size, and routing/error info for comparison.

## Facts
- Script reads OPENAI_API_KEY from /Users/davec/.agentmemory/.env and prompt from /tmp/sem_prompt.txt
- Tests 5 candidate models: qwen3-max, gpt-4o-mini, gemini-2.5-flash, deepseek/deepseek-chat, qwen/qwen3-coder
- API base URL is https://api.kilo.ai/api/openrouter (OpenRouter-compatible chat/completions endpoint)
- Each request uses max_tokens=800, system prompt asks to extract facts as <fact confidence="0.8">X</fact>
- Reports per-model timing, response char count, routed model, or parse/error details with 120s timeout

## Concepts
- LLM benchmarking
- OpenRouter API
- model comparison
- semantic fact extraction

## Files
- `/tmp/bench.py`

_Importance: 4 · Confidence: 1_
