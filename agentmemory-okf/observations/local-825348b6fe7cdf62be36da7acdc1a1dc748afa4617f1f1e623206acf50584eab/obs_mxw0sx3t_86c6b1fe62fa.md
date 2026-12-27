---
type: CommandRun
title: Probe Kilo API endpoints for model list and chat completion
description: Exploratory script verified key, models, and streaming chat completion
resource: agentmemory://observation/obs_mxw0sx3t_86c6b1fe62fa
tags: ["Kilo API", "model enumeration", "streaming chat completion", "SSE", "commandrun"]
timestamp: 2026-12-20T15:48:14.105690+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Ran kilo_probe.py to verify Kilo API connectivity and capabilities. The probe confirmed the API key works, enumerated 474 available models including five kilo-auto routing variants, and successfully initiated a streaming chat completion that returned reasoning deltas from a DeepSeek model.

## Facts
- API key present, length 311
- GET /models returned HTTP 200 with 474 models
- kilo-auto model ids: efficient, free, frontier, balanced, small
- Sample models include deepseek/deepseek-v4.1-flash-1214, anthropic/claude-opus-5.5, google/gemini-4-neon, openai/gpt-6.3-astra, prime-intellect/intellect-4
- POST /chat/completions returned HTTP 200 text/event-stream
- Streaming response model resolved to deepseek/deepseek-v4.1-flash-1214 with reasoning deltas

## Concepts
- Kilo API
- model enumeration
- streaming chat completion
- SSE

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/kilo_probe.py`

_Importance: 5 · Confidence: 1_
