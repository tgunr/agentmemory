---
type: FileRead
title: Read OpenAI-compatible chat completions provider module
description: Tool read_file on providers/openai_compatible.py (32 ms, ok)
resource: agentmemory://observation/obs_mxw0rjne_e3259affaffe
tags: ["OpenAI-compatible API", "Chat Completions streaming", "SSE streaming", "provider pattern", "fileread"]
timestamp: 2026-12-20T15:47:10.010794+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The agent read the openai_compatible.py provider module, which implements OpenAI-compatible /v1/chat/completions streaming for local servers like Ollama, LM Studio, vLLM, and OpenRouter. The file includes a build_payload helper and the OpenAICompatibleProvider class with image support, bearer-token headers, and Ollama thinking-off configuration. This is routine code inspection of a core provider implementation.

## Facts
- File path: /Users/davec/Work/freefall/src/freefall/providers/openai_compatible.py
- Tool: read_file, duration: 32 ms, status: ok
- Module provides OpenAI-compatible Chat Completions streaming for Ollama, LM Studio, vLLM, and OpenRouter
- OLLAMA_PORT = 11434; OLLAMA_THINK_OFF = {"reasoning_effort": "none", "think": False}
- build_payload() constructs streaming request payload with stream_options.include_usage=True
- OpenAICompatibleProvider class: supports_images=True, supports_audio_in=False, vendor="openai-compatible"
- Provider supports think_off flag and reasoning_effort config for Ollama thinking models

## Concepts
- OpenAI-compatible API
- Chat Completions streaming
- SSE streaming
- provider pattern

## Files
- `/Users/davec/Work/freefall/src/freefall/providers/openai_compatible.py`

_Importance: 2 · Confidence: 1_
