---
type: FileRead
title: Read Hermes Configuration
description: Examining config.yaml for model providers and agent settings
resource: agentmemory://observation/obs_mtq6iqgk_3731aedf094c
tags: ["LLM provider configuration", "Ollama model management", "agent lifecycle settings", "fallback providers", "fileread"]
timestamp: 2026-09-06T19:02:50.198443+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 5
confidence: 1
---
# Summary

The user read the Hermes configuration file to understand the available LLM providers, local model availability (Ollama/llama.cpp), and agent behavioral parameters. This provides context for how the AI agent interacts with models and manages task execution.

## Facts
- Default model is kilo-auto/efficient via kilocode provider
- Supports multiple providers: ollama-launch, apple-fm, llamacpp, and kilocode
- Ollama provider has a large list of local models including gemma4, qwen3, and deepseek-r1
- Fallback providers are configured with kilocode and openrouter
- Agent settings include max_turns: 150 and gateway_timeout: 1800

## Concepts
- LLM provider configuration
- Ollama model management
- agent lifecycle settings
- fallback providers

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
