---
type: FileRead
title: Read Hermes profile config.yaml
description: /Users/davec/.hermes/profiles/ranch/config.yaml
resource: agentmemory://observation/obs_mucx7rza_23f04b351297
tags: ["Hermes config", "LLM provider configuration", "AI agent configuration", "Ollama", "fileread"]
timestamp: 2026-09-22T17:01:04.482628+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

Read the Hermes ranch profile config.yaml, which defines the AI agent's model defaults, LLM provider endpoints (remote kilocode gateway plus local Ollama, Apple FM, and llama.cpp instances), agent runtime parameters, enabled toolsets, and assistant personalities. This reveals the full inference topology and behavioral configuration for the agent.

## Facts
- Default model: kilo-auto/balanced via kilocode provider at https://api.kilo.ai/api/gateway with ollama_num_ctx 65536
- Providers configured: ollama-launch (http://127.0.0.1:11434/v1), apple-fm (http://localhost:8001/v1), llamacpp (http://127.0.0.1:8081/v1)
- Ollama provider lists 46+ models including qwen2.5-coder, qwen3, deepseek, llama, phi3, ministral, and gpt-oss variants
- Agent settings: max_turns 150, gateway_timeout 1800s, tool_use_enforcement auto, environment_probe true, coding_context auto
- Toolsets: hermes-cli and web; personalities defined include catgirl, concise, creative, helpful, hype, kawaii, noir (output truncated)

## Concepts
- Hermes config
- LLM provider configuration
- AI agent configuration
- Ollama

## Files
- `/Users/davec/.hermes/profiles/ranch/config.yaml`

_Importance: 3 · Confidence: 1_
