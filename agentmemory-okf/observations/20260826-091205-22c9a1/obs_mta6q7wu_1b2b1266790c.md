---
type: Search
title: Search for model switching and endpoint logic
description: Grep results for model-related endpoints and routes in Python files
resource: agentmemory://observation/obs_mta6q7wu_1b2b1266790c
tags: ["model discovery", "API endpoint heuristics", "OpenRouter API", "model routing", "search"]
timestamp: 2026-08-26T14:24:20.619479+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The search identifies how the system interacts with different provider model catalogs. It reveals that model discovery logic is heavily centralized in hermes_cli/models.py, with specific handling for different API patterns (OpenAI-compatible vs. specialized endpoints).

## Facts
- Found multiple references to model endpoints (e.g., /models, /v1/models) across various providers.
- OpenRouter uses OPENROUTER_MODELS_URL.
- TTS tool uses a model-specific generateContent endpoint.
- MiniMax is noted as not exposing a /models endpoint.
- Logic for Anthropic, Nous, and DeepInfra model discovery is implemented in hermes_cli/models.py.

## Concepts
- model discovery
- API endpoint heuristics
- OpenRouter API
- model routing

## Files
- `hermes_constants.py`
- `tools/tts_tool.py`
- `hermes_cli/context_switch_guard.py`
- `hermes_cli/models.py`

_Importance: 5 · Confidence: 1_
