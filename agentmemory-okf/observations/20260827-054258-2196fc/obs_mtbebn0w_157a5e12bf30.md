---
type: FileRead
title: Hermes config.yaml contains AI provider endpoints and model lists
description: Read /Users/davec/.hermes/config.yaml via post_tool_call hook
resource: agentmemory://observation/obs_mtbebn0w_157a5e12bf30
tags: ["LLM provider configuration", "AI model endpoints", "fallback provider chain", "fileread"]
timestamp: 2026-08-27T10:44:43.460879+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

Read the Hermes configuration file to inspect AI model provider settings. The file defines local and remote LLM endpoints, default models, context lengths, and fallback provider chains, relevant for understanding how the agent routes model requests.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- Default model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Default provider: turboquant at http://127.0.0.1:8000/v1
- Configured providers: ollama-launch, apple-fm, llamacpp, kilocode, turboquant
- Fallback providers include kilocode (kilo-auto/free), openrouter (tencent/hy3:free), and kilocode (stepfun/step-3.7-flash:free)
- Kilocode API key partially present (eyJhbG...4JdE); content truncated after line 130

## Concepts
- LLM provider configuration
- AI model endpoints
- fallback provider chain

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
