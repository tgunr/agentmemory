---
type: FileRead
title: Read context length cache YAML
description: /Users/davec/.hermes/context_length_cache.yaml
resource: agentmemory://observation/obs_mvw8b8sm_897bbfd2d547
tags: ["context length cache", "LLM model configuration", "YAML configuration file", "fileread"]
timestamp: 2026-10-31T09:59:01.698255+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

Read the Hermes context length cache YAML file, which maps model identifiers to their maximum context window sizes across local and remote inference endpoints. This configuration informs token budgeting and model selection in the AI agent's runtime.

## Facts
- File contains model context length mappings for local Ollama endpoints (127.0.0.1:11434) and remote inference APIs
- Context lengths range from 4096 (nous-hermes2) to 1048576 tokens (gemini-3.5-flash, meituan/longcat-2.5-preview)
- Includes duplicate/trailing-slash variants for several models (e.g., llama3.2:3b, qwen2.5-coder:14b, qwen3:1.7b)
- 49 lines total, 2669 bytes, not truncated

## Concepts
- context length cache
- LLM model configuration
- YAML configuration file

## Files
- `/Users/davec/.hermes/context_length_cache.yaml`

_Importance: 3 · Confidence: 1_
