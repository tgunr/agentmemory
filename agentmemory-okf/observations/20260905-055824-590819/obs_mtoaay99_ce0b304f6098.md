---
type: Observation
title: Updated local LLM memory entries for Ollama and llama.cpp
description: Memory tool replaced 2 entries documenting local model infrastructure
resource: agentmemory://observation/obs_mtoaay99_ce0b304f6098
tags: ["Ollama launchd agent", "llama.cpp server", "json_schema middleware", "Hermes gateway", "memory compression", "observation"]
timestamp: 2026-09-05T11:13:13.191865+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 5
confidence: 1
---
# Summary

The memory tool applied two replace operations updating local LLM documentation: Ollama configuration moved to com.davec.ollama-lan launchd with strict exec requirements, and pve.local llama.cpp details were refreshed including middleware, Hermes gateway wiring, and single-worker wedge limitations. The write completed successfully with the memory store at 98% capacity.

## Facts
- Ollama served by com.davec.ollama-lan launchd agent; net.polymicro.ollama disabled for stealing port 11434
- start-ollama.sh final exec ollama serve must have no trailing & or launchd loses env/tracking
- Verify Ollama environment via ps eww <pid>|grep OLLAMA
- TurboQuant-MLX retired
- pve.local local LLM: llama.cpp 127.0.0.1:8080, CPU-only, n_ctx 131072, Qwen2.5-14B-Instruct q4_K_M
- json_schema middleware rewrites to json_object; Hermes gateway wired via Custom endpoint
- Single-worker can wedge on long gens causing Hermes fallback; short checks OK; ~3 tok/s CPU
- Memory store at 98% usage (4,027/4,096 chars), 14 entries, 2 operations applied successfully

## Concepts
- Ollama launchd agent
- llama.cpp server
- json_schema middleware
- Hermes gateway
- memory compression

## Files
- `memory`

_Importance: 5 · Confidence: 1_
