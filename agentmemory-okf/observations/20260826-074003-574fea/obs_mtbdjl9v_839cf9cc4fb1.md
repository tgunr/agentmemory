---
type: CommandRun
title: Inspected Hermes global LLM provider config
description: Read /Users/davec/.hermes/config.yaml to identify gateway provider endpoints and default models
resource: agentmemory://observation/obs_mtbdjl9v_839cf9cc4fb1
tags: ["LLM gateway configuration", "provider base_url and default_model", "local model endpoints", "Ollama and MLX models", "commandrun"]
timestamp: 2026-08-27T10:22:54.832366+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 4
confidence: 1
---
# Summary

The terminal inspection exposed the global Hermes configuration's provider section, showing multiple local and cloud model endpoints plus default models. This matters because the gateway's routing and timeouts depend on these exact base URLs and models.

## Facts
- Main provider entry is turboquant with base_url http://127.0.0.1:8000/v1.
- An endpoint at http://127.0.0.1:11434/v1 uses default_model gemma4:12b-mlx.
- Endpoint http://localhost:8001/v1 has default_model system.
- Endpoint http://127.0.0.1:8081/v1 has default_model llama3.2:3b.
- Provider endpoint https://api.kilo.ai/api/gateway uses default_model kilo-auto/efficient.
- Another endpoint uses http://127.0.0.1:8000/v1 with default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- Provider list includes kilocode and openrouter; gateway_timeout is 1800; cloud_provider is browser-use; apple-fm and nested kilocode provider entries also appear.

## Concepts
- LLM gateway configuration
- provider base_url and default_model
- local model endpoints
- Ollama and MLX models

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
