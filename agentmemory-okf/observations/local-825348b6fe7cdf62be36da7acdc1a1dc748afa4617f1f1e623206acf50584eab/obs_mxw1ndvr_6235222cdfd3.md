---
type: FileRead
title: Read OpenAI-compatible provider source (first 120 lines)
description: sed -n '1,120p' src/freefall/providers/openai_compatible.py in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxw1ndvr_6235222cdfd3
tags: ["OpenAI-compatible API", "Ollama thinking mode", "streaming chat completions", "provider abstraction", "fileread"]
timestamp: 2026-12-20T16:11:55.527645+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Read the first 120 lines of src/freefall/providers/openai_compatible.py to inspect how the base OpenAI-compatible provider builds chat completion payloads and handles Ollama thinking mode. The module defines payload construction with image support and flags for reasoning_effort/think_off, serving as the base class for OpenRouter and similar /v1/chat/completions servers.

## Facts
- Command completed successfully (status ok, duration 87ms)
- File defines OpenAI-compatible Chat Completions streaming provider for Ollama, LM Studio, vLLM, and OpenRouter subclasses
- OLLAMA_PORT = 11434
- OLLAMA_THINK_OFF = {"reasoning_effort": "none", "think": False} disables thinking on Ollama
- build_payload() assembles messages, converts images to image_url parts with data_url(), appends user role if missing
- OpenAICompatibleProvider: supports_images=True, supports_audio_in=False, vendor="openai-compatible"
- payload() merges think_off (OLLAMA_THINK_OFF) or reasoning_effort into the request body
- Class constructor sets self.name = f"{vendor}:{model}" and coordinate_space via model_space(model)

## Concepts
- OpenAI-compatible API
- Ollama thinking mode
- streaming chat completions
- provider abstraction

## Files
- `src/freefall/providers/openai_compatible.py`

_Importance: 4 · Confidence: 1_
