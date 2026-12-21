---
type: FileRead
title: Read Hermes config provider and fallback setup
description: Inspected /Users/davec/.hermes/config.yaml provider definitions and toolsets.
resource: agentmemory://observation/obs_mtbmoxed_dfbc3176a85f
tags: ["Hermes configuration", "Ollama local models", "OpenAI-compatible API endpoints", "fallback providers", "MLX quantized models", "context length settings", "fileread"]
timestamp: 2026-08-27T14:39:00.371525+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

The read exposed the local and cloud provider configuration for the Hermes agent, including default models, endpoints, context limits, API-key handling, and fallback routing. This is useful for understanding available model backends and how requests may fail over.

## Facts
- Read /Users/davec/.hermes/config.yaml, a 1,136-line file, retrieving the provider configuration section near the top.
- Ollama provider uses http://127.0.0.1:11434/v1, defaults to gemma4:12b-mlx, and lists many local models including north-mini-code-1.0:mlx-nvfp4, qwen3 variants, gpt-oss, devstral, deepseek-r1, llama3.x, and Mistral variants.
- Apple FM provider uses http://localhost:8001/v1 with api_key not-needed, default model system, and model discovery enabled.
- llama.cpp provider uses http://127.0.0.1:8081/v1, defaults to llama3.2:3b, and sets 65536 context length for listed models and globally.
- Kilo Code provider uses https://api.kilo.ai/api/gateway with the KILOCODE_API_KEY environment variable, defaults to kilo-auto/efficient, and defines kilo-auto/free, kilo-auto/efficient, and kilo-auto/balanced at 65536 context length.
- TurboQuant MLX coder provider uses http://127.0.0.1:8000/v1, defaults to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, and lists quantized Qwen models with 262144 or 131072 context lengths.
- Fallback providers are kilocode/kilo-auto/free, openrouter/tencent/hy3:free, kilocode/stepfun/step-3.7-flash:free, and kilocode/tencent/hy3:free.
- The toolsets section includes hermes-cli.

## Concepts
- Hermes configuration
- Ollama local models
- OpenAI-compatible API endpoints
- fallback providers
- MLX quantized models
- context length settings

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
