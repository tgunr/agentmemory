---
type: Error
title: Memory add failed: store at capacity (4034/4096 chars)
description: post_tool_call memory hook rejected 566-char pve.local LLM entry
resource: agentmemory://observation/obs_mthfzt7k_c6daa5e71fb3
tags: ["memory capacity management", "llama.cpp server", "Hermes gateway", "json_schema middleware", "local LLM", "error"]
timestamp: 2026-08-31T16:18:07.899909+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The post_tool_call memory add action failed because the memory store is nearly full (4,034 of 4,096 chars). The entry to add documented the pve.local llama.cpp server serving Qwen2.5-14B-Instruct q4_K_M, its CPU-only configuration, Hermes gateway wiring, and known single-worker wedging issues. The system instructed consolidation—using 'replace' to merge overlapping entries or 'remove' to drop stale ones—before retrying the add.

## Facts
- Memory store is at 4,034/4,096 chars; adding the 566-char entry would exceed the limit
- Rejected entry describes pve.local local LLM: llama.cpp server on 127.0.0.1:8080, CPU-only (-ngl 0 -t 48), n_ctx 131072, serving Qwen2.5-14B-Instruct q4_K_M (~9GB) from ~/models
- Server built via PyPI sdist (GitHub throttled); json_schema middleware patch rewrites Hermes json_schema to json_object
- Hermes gateway on pve.local wired to this model as Custom endpoint; known issue: single-worker server wedges on long generations causing Hermes timeout/fallback
- Direct health checks return 200 OK (~5-10s for short prompts); generation speed ~3 tok/s on CPU
- System advised consolidating via 'replace' to merge overlapping entries or 'remove' stale entries, then retrying the add

## Concepts
- memory capacity management
- llama.cpp server
- Hermes gateway
- json_schema middleware
- local LLM

## Files
- `~/models`

_Importance: 5 · Confidence: 1_
