---
type: conversation
title: User selects existing Ollama model for llama.cpp Hermes provider
description: Clarify hook: no local .gguf model exists yet
resource: agentmemory://observation/obs_msakj8pu_734dbe3be4ce
tags: ["llama.cpp", "Hermes provider", "Ollama", "GGUF", "config.yaml", "conversation"]
timestamp: 2026-08-01T16:11:07.128630+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The post_tool_call clarify hook asked how to set up llama.cpp as a Hermes provider given no local .gguf model. The user selected using existing Ollama models through llama.cpp rather than downloading a new GGUF, so llama-server will need to be configured against Ollama model files instead of HF Hub.

## Facts
- No local .gguf model exists yet; llama.cpp setup as a Hermes provider was pending user input
- Four setup options were offered: pull HF model (llama3.2-3B-Instruct Q4_K_M) as launchd service on :8080, point at existing GGUF, register provider in config.yaml only, or use existing Ollama model via llama.cpp
- User chose: use one of my existing Ollama models via llama.cpp instead of downloading a new GGUF

## Concepts
- llama.cpp
- Hermes provider
- Ollama
- GGUF
- config.yaml

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
