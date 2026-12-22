---
type: CommandRun
title: Probed localhost and mini.local MLX API on port 8000
description: Health and model list endpoints checked; Hermes provider configs grepped for port references
resource: agentmemory://observation/obs_mta3y7fz_475d844eb1cb
tags: ["MLX model server API health check", "Hermes LLM provider configuration", "localhost:8000 OpenAI-compatible endpoint", "commandrun"]
timestamp: 2026-08-26T13:06:34.187927+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A shell loop probed port 8000 on localhost and mini.local, confirming both MLX model servers are healthy and exposing the same three Qwen3 models via an OpenAI-compatible /v1/models endpoint. A subsequent grep of Hermes profile configs showed multiple profiles (develop, ollama, ai, cc) configured to point at local provider URLs on ports 8000/8001, aligning the local inference stack with Hermes client configuration.

## Facts
- localhost:8000/health returns {"status": "ok"} [exit:0]
- mini.local:8000/health returns {"status": "ok"} [exit:0]
- Both hosts serve 3 models on /v1/models: mlx-community/Qwen3.5-9B-4bit, mlx-community/Qwen3.5-4B-MLX-4bit, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Hermes profiles (ai, cc, develop, ollama) reference URLs on ports 8000, 8001, 11434, and 64832 across /Users/davec/.hermes/profiles/*/config.yaml
- develop and ollama profiles use base_url/api pointing to 127.0.0.1:8000/v1 or localhost:8000/v1

## Concepts
- MLX model server API health check
- Hermes LLM provider configuration
- localhost:8000 OpenAI-compatible endpoint

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
