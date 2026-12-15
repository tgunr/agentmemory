---
type: discovery
title: Ollama environment and model inventory
description: Checking Ollama version and available local LLMs
resource: agentmemory://observation/obs_msak05k8_d24defb41255
tags: ["Ollama", "LLM model inventory", "quantization", "context length", "discovery"]
timestamp: 2026-08-01T15:56:16.800547+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 3
confidence: 1
---
# Summary

The user inspected the local Ollama installation to determine which models are available for use. This provides context on model capabilities (like tool use and thinking) and parameter sizes available for tasks.

## Facts
- Ollama version is 0.32.3 located at /usr/local/bin/ollama
- Available models include various qwen3 sizes (0.6b, 1.7b, 4b, 8.2b, 14.8b)
- Other available models: laguna-xs-2.1 (33.4B), qwen3.6:35b-a3b (36.0B), and ornith:9b
- Most models support 'completion', 'tools', and 'thinking' capabilities

## Concepts
- Ollama
- LLM model inventory
- quantization
- context length

_Importance: 3 · Confidence: 1_
