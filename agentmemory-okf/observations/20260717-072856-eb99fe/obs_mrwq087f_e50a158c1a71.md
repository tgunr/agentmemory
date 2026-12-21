---
type: FileRead
title: Read Ollama router config.example.yaml (63 lines)
description: Example configuration for the mcp-ollama-router: Ollama host, memory safety margin, routing method, and utterance-based routes
resource: agentmemory://observation/obs_mrwq087f_e50a158c1a71
tags: ["Ollama model router", "YAML configuration schema", "embedding-based routing", "LLM-based routing", "VRAM gating", "utterance classification", "local LLM model selection", "fileread"]
timestamp: 2026-07-22T23:35:31.457336+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 4
confidence: 1
---
# Summary

Read the example configuration for the mcp-ollama-router project, which defines the Ollama host, a memory safety margin, routing method (embedding or llm), and three utterance-based routes (coding, math, general) each mapping to candidate models with minimum VRAM requirements. This reveals the full config schema: routes use utterance lists for classification and model entries with min_vram_gb gating selection.

## Facts
- Config is 63 lines, 1705 bytes; file not truncated, not binary
- ollama.host: "http://localhost:11434"
- memory.safety_margin_gb: 2.0 (minimum free RAM/VRAM to keep available)
- router.method: "embedding" (fast, ~10-50ms); 'llm' alternative is more robust at ~200-500ms
- router.llm_model: "qwen2.5:1.5b"; comment recommends "arch-router:1.5b" or "qwen2.5:1.5b" (fast, trained for routing)
- three routes: coding, math, general; each has utterances (trigger phrases) and a models list
- coding route models: qwen2.5-coder:7b (min_vram_gb 5.0) and deepseek-coder:6.7b (min_vram_gb 4.5)
- math route models: qwen2.5-math:7b (min_vram_gb 5.0)
- general route models: llama3.2:3b (min_vram_gb 2.0) and phi3:mini (min_vram_gb 2.5)
- coding utterances include "write a function", "debug this code", "python script", "typescript class", "fix this bug", "refactor this", "create a dockerfile", "write a script"
- math utterances include "solve this equation", "calculate the integral", "mathematical proof", "statistics problem", "word problem", "how old are they"
- general utterances include "what is", "explain", "summarize", "write an email", "write a story", "differences between", "key differences"
- each model entry has name, min_vram_gb, and description fields

## Concepts
- Ollama model router
- YAML configuration schema
- embedding-based routing
- LLM-based routing
- VRAM gating
- utterance classification
- local LLM model selection

## Files
- `/Volumes/AI/Servers/MCP/mcp-ollama-router/config.example.yaml`

_Importance: 4 · Confidence: 1_
