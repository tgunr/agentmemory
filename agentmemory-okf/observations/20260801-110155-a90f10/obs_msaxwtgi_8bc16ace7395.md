---
type: discovery
title: local-model-providers skill documentation retrieved
description: Viewing skill_view output for configuring local OpenAI-compatible inference servers with Hermes
resource: agentmemory://observation/obs_msaxwtgi_8bc16ace7395
tags: ["local model providers", "OpenAI-compatible API", "Hermes configuration", "LLM inference server", "parameter incompatibility", "discovery"]
timestamp: 2026-08-01T22:25:35.770025+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

The skill_view tool retrieved the local-model-providers skill documentation (v1.0.0), which describes how to configure local OpenAI-compatible inference servers—Ollama, vLLM, llama.cpp, and Apple Foundation Models—with the Hermes Agent. It includes YAML configuration examples, server startup commands, default ports, and solutions for provider-specific parameter incompatibilities such as unsupported reasoning_effort, developer role message rejection, and context window parameters.

## Facts
- Skill name: local-model-providers, version 1.0.0
- Tags: local, ollama, vllm, llama.cpp, apple-fm, openai-compatible, custom-provider
- Config file: ~/.hermes/config.yaml with providers section
- Ollama default port: 11434; vLLM: 8000; llama.cpp: 8080; Apple Foundation Models: 8001
- Common parameter incompatibilities: reasoning_effort rejection, developer role messages, num_ctx context parameters

## Concepts
- local model providers
- OpenAI-compatible API
- Hermes configuration
- LLM inference server
- parameter incompatibility

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
