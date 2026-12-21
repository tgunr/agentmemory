---
type: CommandRun
title: Switched agentmemory .env LLM endpoint from local Ollama to Kilo gateway
description: Commented out localhost Ollama config and enabled Kilo API settings in ~/.agentmemory/.env
resource: agentmemory://observation/obs_mwuorwwb_992d05392e38
tags: ["agentmemory .env configuration", "LLM provider switching", "Ollama local inference", "Kilo AI gateway", "environment variable fallback order", "commandrun"]
timestamp: 2026-11-24T12:44:03.275139+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

The agentmemory configuration was migrated away from a local Ollama inference server (127.0.0.1:11434, qwen3:1.7b) to the remote Kilo AI gateway with the kilo/kilo-auto/balanced model. Both the old and new settings were toggled via sed with an active OPENAI_API_KEY present, and the grep verification confirmed the final state. This changes which LLM backend the memory system's summarization/extraction pipeline calls, and the env comments also reveal the provider fallback ordering used by the code.

## Facts
- Commented out OPENAI_BASE_URL=http://127.0.0.1:11434/v1 in ~/.agentmemory/.env
- Commented out OPENAI_MODEL=qwen3:1.7b
- Uncommented OPENAI_BASE_URL=https://api.kilo.ai/api/gateway
- Uncommented OPENAI_MODEL=kilo/kilo-auto/balanced
- Command completed with exit code 0 and error null
- .env comment documents API key detection order: OPENAI_API_KEY → MINIMAX_API_KEY → ANTHROPIC_API_KEY
- .env comment documents embedding order: OPENAI_API_KEY → VOYAGE_API_KEY → COHERE_API_KEY → OPENROUTER_API_KEY
- Embedding reuses OPENAI_API_KEY / OPENAI_BASE_URL when EMBEDDING_PROVIDER=openai
- OPENAI_API_KEY is now set (redacted value), active alongside the Kilo gateway endpoint

## Concepts
- agentmemory .env configuration
- LLM provider switching
- Ollama local inference
- Kilo AI gateway
- environment variable fallback order

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
