---
type: FileRead
title: Read Hermes configuration file
description: /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_msak1j12_3e9dafc6d0cd
tags: ["LLM provider configuration", "Ollama", "Agent personalities", "YAML configuration", "fileread"]
timestamp: 2026-08-01T15:57:20.903599+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 5
confidence: 1
---
# Summary

The user read the global Hermes configuration file to understand the available model providers, local Ollama models, and agent personality settings. This provides context for how the AI agent interacts with different LLM backends.

## Facts
- Default model is set to tencent/hy3:free via nous provider.
- Ollama provider is configured at http://127.0.0.1:11434/v1 with default model gemma4:12b-mlx.
- Apple FM provider is configured at http://localhost:8001/v1.
- Agent settings include max_turns: 150 and gateway_timeout: 1800.
- Multiple personalities are defined: catgirl, concise, creative, helpful, hype, kawaii, and noir.

## Concepts
- LLM provider configuration
- Ollama
- Agent personalities
- YAML configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
