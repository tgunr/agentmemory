---
type: CommandRun
title: Query Hermes model configuration
description: Checking the currently active LLM model and provider
resource: agentmemory://observation/obs_mufofhpk_534588c76105
tags: ["LLM configuration", "llamacpp", "chat completions", "context window", "commandrun"]
timestamp: 2026-09-24T15:18:26.403684+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 3
confidence: 1
---
# Summary

The user executed a command to verify the current Hermes configuration. The output reveals the system is using a Qwen3.5 model via llama.cpp, but notes that the running process may be using stale code until a manual restart is performed.

## Facts
- Model: Qwen3.5-0.8B-BF16
- Provider: llamacpp
- Base URL: http://127.0.0.1:8081/v1
- Ollama context window: 65536
- API mode: chat_completions
- Warning: A manual restart of the Hermes serve process (PID 4955) is pending

## Concepts
- LLM configuration
- llamacpp
- chat completions
- context window

_Importance: 3 · Confidence: 1_
