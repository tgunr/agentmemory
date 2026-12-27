---
type: FileRead
title: Benchmark results for Ollama 8B model
description: /tmp/ollama_8b.json — three test cases (code, reason, explain)
resource: agentmemory://observation/obs_mtblwzlf_ff003d04ce24
tags: ["Ollama benchmark", "LLM performance metrics", "tok/s throughput", "TTFT", "fileread"]
timestamp: 2026-08-27T14:17:16.847821+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

Read a JSON benchmark file for an 8B Ollama model showing three test cases. The code and reason cases had empty output at ~12 tok/s, while the explain case achieved 119.8 tok/s with a 26.8s time-to-first-token and produced a TCP reliability explanation.

## Facts
- Model identified as Ollama 8B; file contains three benchmark entries: code, reason, explain.
- code (coding): 400 comp tokens, 32.09s total, 12.46 tok/s, peak RSS 10797.8 MB, output empty.
- reason (reasoning): 400 comp tokens, 31.09s total, 12.87 tok/s, peak RSS 10797.8 MB, output empty.
- explain (general): ttft 26.785s, 400 comp tokens, 30.12s total, 3.34s gen time, 119.8 tok/s, peak RSS 10852.6 MB, output about TCP reliability.

## Concepts
- Ollama benchmark
- LLM performance metrics
- tok/s throughput
- TTFT

## Files
- `/tmp/ollama_8b.json`

_Importance: 3 · Confidence: 1_
