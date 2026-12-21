---
type: CommandRun
title: Inspected ~/.agentmemory/.env for LLM and embedding config
description: Terminal grep with redaction over the environment file succeeded with exit code 0
resource: agentmemory://observation/obs_mxmshgwq_7a42ea595590
tags: ["agent memory configuration", "LLM summarisation", "OpenAI-compatible gateway", "embedding dimensions", "environment variable detection order", "commandrun"]
timestamp: 2026-12-14T04:45:27.386994+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the agent memory environment configuration while masking likely secrets. The output reveals active OpenAI-compatible gateway and model settings plus the embedding and LLM detection logic relevant to summarization and memory operations.

## Facts
- The command grepped ~/.agentmemory/.env for openai, summarise, api_key, and base_url, then applied regex redactions and returned the first 30 matching lines with exit code 0.
- Commented config shows LLM provider detection order: OPENAI_API_KEY, MINIMAX_API_KEY, ANTHROPIC_API_KEY, GEMINI_API_KEY, OPENROUTER_API_KEY, then noop; LLM-backed summarisation, reflection, and consolidation are disabled in that commented block.
- Active values include OPENAI_BASE_URL=https://api.kilo.ai/api/gateway/v1, OPENAI_MODEL=kilo-auto/small, OPENAI_EMBEDDING_MODEL=qwen3-embedding:latest, and OPENAI_EMBEDDING_DIMENSIONS=4096.
- An active OPENAI_API_KEY entry exists but was masked by the command's redaction.
- Embedding detection order is EMBEDDING_PROVIDER override, GEMINI_API_KEY, OPENAI_API_KEY, VOYAGE_API_KEY, COHERE_API_KEY, OPENROUTER_API_KEY; EMBEDDING_PROVIDER can be local, openai, voyage, cohere, gemini, or openrouter.
- MAX_TOKENS=4096 is documented for LLM completion tokens on compression and summarise calls, and OPENAI_TIMEOUT_MS is an alias honoured by the OpenAI LLM path.

## Concepts
- agent memory configuration
- LLM summarisation
- OpenAI-compatible gateway
- embedding dimensions
- environment variable detection order

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
