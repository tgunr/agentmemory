---
type: FileRead
title: Read Hermes config for model providers and agent settings
description: Local Ollama, Apple FM, and Nous model configuration
resource: agentmemory://observation/obs_msahqiam_15bcdf9b0fde
tags: ["Hermes configuration", "Ollama provider", "model fallback", "agent runtime settings", "Apple FM provider", "fileread"]
timestamp: 2026-08-01T14:52:47.456700+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 3
confidence: 1
---
# Summary

Read /Users/davec/.hermes/config.yaml and captured the Hermes model-provider, toolset, and agent runtime configuration. It defines a Nous default model, local Ollama and Apple FM providers, a fallback provider, and agent limits; the output was truncated after the personalities section.

## Facts
- Default model is tencent/hy3:free using provider nous and base_url https://inference-api.nousresearch.com/v1; ollama_num_ctx is 65536.
- Ollama provider ollama-launch uses http://127.0.0.1:11434/v1, default_model gemma4:12b-mlx, discover_models false, and lists many local models including qwen2.5-coder variants, qwen3 variants, deepseek-r1, llama3.x, devstral, gpt-oss, ministral-3, and others.
- Apple FM provider apple-fm uses http://localhost:8001/v1 with api_key not-needed, default_model system, and discover_models true.
- fallback_providers contains stepfun/step-3.7-flash:free; toolsets are hermes-cli and web.
- Agent settings include max_turns 150, gateway_timeout 1800, restart_drain_timeout 180, api_max_retries 3, tool_use_enforcement auto, disabled_toolsets empty, and personality definitions including catgirl, concise, creative, helpful, hype, kawaii, and noir; the read output was truncated after the personalities section.

## Concepts
- Hermes configuration
- Ollama provider
- model fallback
- agent runtime settings
- Apple FM provider

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
