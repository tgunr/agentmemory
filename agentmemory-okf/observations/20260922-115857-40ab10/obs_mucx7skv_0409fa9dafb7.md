---
type: FileRead
title: Read Hermes system configuration YAML
description: /Users/davec/.hermes/profiles/systems/config.yaml
resource: agentmemory://observation/obs_mucx7skv_0409fa9dafb7
tags: ["YAML configuration", "AI model provider", "Ollama", "API gateway", "Hermes agent config", "fileread"]
timestamp: 2026-09-22T17:01:05.259145+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 4
confidence: 1
---
# Summary

The agent read the Hermes system configuration file, revealing model provider settings that include a remote kilocode API gateway and multiple local providers (Ollama, Apple FM, llama.cpp) with extensive model lists. The config also defines agent parameters such as max turns, timeouts, tool_use_enforcement, and enabled toolsets. A partial API key was present in the raw output but was redacted per secret handling rules.

## Facts
- File path: /Users/davec/.hermes/profiles/systems/config.yaml
- Default provider: kilocode, base URL: https://api.kilo.ai/api/gateway, default model: kilo-auto/efficient
- Configured providers: ollama-launch (http://127.0.0.1:11434/v1), apple-fm (http://localhost:8001/v1), llamacpp (http://127.0.0.1:8081/v1)
- ollama-launch lists 80+ models including qwen3, llama, deepseek, gemma, codestral, ministral, and others
- Agent settings: max_turns 150, gateway_timeout 1800s, tool_use_enforcement auto, environment_probe true
- Toolsets: hermes-cli, web; fallback_providers is empty
- Partial API key visible in output (JWT-like prefix eyJhbG...) treated as secret

## Concepts
- YAML configuration
- AI model provider
- Ollama
- API gateway
- Hermes agent config

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
