---
type: discovery
title: Inventory local LLM models and environment config
description: Listing available Ollama models and checking agent memory settings
resource: agentmemory://observation/obs_muygc7r0_d8d3969327f5
tags: ["Ollama models", "LLM inventory", "environment variables", "local inference", "discovery"]
timestamp: 2026-10-07T18:39:33.942391+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 3
confidence: 1
---
# Summary

The agent inspected the local Ollama model library to identify suitable LLMs for tasks. It also attempted to verify the agent's memory provider configuration in the .env file.

## Facts
- Ollama contains a wide variety of models including nimble, qwen2.5-coder, deepseek-r1 (various sizes), codestral, and gemma3.
- The system uses ~/.agentmemory/.env for embedding and model configuration.
- Deepseek-r1 models are available in 32b, 14b, and latest (unspecified size) variants.

## Concepts
- Ollama models
- LLM inventory
- environment variables
- local inference

## Files
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
