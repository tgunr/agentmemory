---
type: FileRead
title: Read Hermes Configuration
description: Inspecting /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mufmjnn6_94d1558b7eb6
tags: ["Mixture-of-Agents (MOA)", "LLM Configuration", "Model Aggregation", "Ollama", "Llama.cpp", "fileread"]
timestamp: 2026-09-24T14:25:41.488513+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 5
confidence: 1
---
# Summary

The user read the global Hermes configuration file to understand the current model settings, MOA (Mixture-of-Agents) presets, and available local/cloud providers. This provides context for the model environment and orchestration capabilities.

## Facts
- The configuration defines 'moa' presets including 'free-mix', 'all-free-cloud', and 'default'.
- Default model is set to Qwen3.5-0.8B-BF16 via llamacpp at http://127.0.0.1:8081/v1.
- An 'ollama-launch' provider is configured with a long list of available models, including various Qwen, Gemma, and DeepSeek variants.
- MOA (Mixture-of-Agents) settings include aggregator models and reference model policies.

## Concepts
- Mixture-of-Agents (MOA)
- LLM Configuration
- Model Aggregation
- Ollama
- Llama.cpp

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
