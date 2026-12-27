---
type: discovery
title: Checked Ollama availability and agentmemory LLM configuration
description: Diagnostic curl to 127.0.0.1:11434 plus grep of agentmemory .env files (keys masked)
resource: agentmemory://observation/obs_mrtp4yac_6f485b845995
tags: ["Ollama local LLM endpoint", "agentmemory configuration", "OPENAI_BASE_URL / OpenAI-compatible API", "embedding dimensions / embedding model", "nvfp4 quantization", "discovery"]
timestamp: 2026-07-20T20:47:53.743728+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

The agent verified whether a local Ollama server was available and how agentmemory is wired to it. Ollama responded on port 11434 with a specific quantized model, while the alternate env path /Volumes/AI/agentmemory/.env had no relevant config; the home-level config routes LLM calls through the local Ollama-compatible endpoint using qwen3-coder with a 4096-dim embedding model. This matters because any agentmemory/LLM work depends on this local endpoint being up and correctly configured.

## Facts
- Ollama is running on 127.0.0.1:11434 and serves model north-mini-code-1.0:mlx-nvfp4 (nvfp4 quantization, ~19.7GB, last modified 2026-07-17)
- /Volumes/AI/agentmemory/.env does not exist or contains no OPENAI_/AGENTMEMORY_LLM/OLLAMA lines (grep returned nothing)
- /Users/davec/.agentmemory/.env sets OPENAI_BASE_URL=http://127.0.0.1:11434/v1 (pointing at local Ollama) and OPENAI_MODEL=qwen/qwen3-coder
- AGENTMEMORY_LLM_TIMEOUT_MS=120000, OPENAI_EMBEDDING_MODEL=qwen3-embedding:latest, OPENAI_EMBEDDING_DIMENSIONS=4096
- OPENAI_API_KEY is present in /Users/davec/.agentmemory/.env but value was redacted in output

## Concepts
- Ollama local LLM endpoint
- agentmemory configuration
- OPENAI_BASE_URL / OpenAI-compatible API
- embedding dimensions / embedding model
- nvfp4 quantization

## Files
- `/Users/davec/.agentmemory/.env`
- `/Volumes/AI/agentmemory/.env`

_Importance: 5 · Confidence: 1_
