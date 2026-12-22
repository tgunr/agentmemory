---
type: CommandRun
title: Verified Hermes llama.cpp provider completion and config
description: Terminal curl to local Hermes endpoint plus provider config lookup
resource: agentmemory://observation/obs_msalxmj0_f8732e1cce76
tags: ["LLM completion", "Hermes provider", "llama.cpp", "OpenAI-compatible API", "proveedor Hermes", "commandrun"]
timestamp: 2026-08-01T16:50:18.036498+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

A raw chat completion was sent directly to the Hermes provider endpoint (bypassing the agent loop) and returned a valid "OK" response, confirming the llama.cpp-backed model is serving. The active Hermes config was then inspected and shows the llamacpp provider is registered pointing at the same local endpoint with llama3.2:3b as the default model.

## Facts
- curl POST to http://127.0.0.1:8081/v1/chat/completions with model llama3.2:3b returned assistant content "OK" with finish_reason "stop"
- `~/.local/bin/hermes config get providers.llamacpp` shows api: http://127.0.0.1:8081/v1, name: llama.cpp, default_model: llama3.2:3b, models: ["llama3.2:3b"], context_length: 65536, discover_models: false, api_key: not-needed
- Command exit_code was 0 with no error

## Concepts
- LLM completion
- Hermes provider
- llama.cpp
- OpenAI-compatible API
- proveedor Hermes

## Files
- `~/.local/bin/hermes`

_Importance: 4 · Confidence: 1_
