---
type: discovery
title: Discover Skill: local-model-providers
description: Documentation for configuring local OpenAI-compatible inference servers
resource: agentmemory://observation/obs_mx99ncm5_f07d09e32d58
tags: ["local-inference", "OpenAI-compatible API", "Apple Foundation Models", "apple-fm", "llama.cpp", "vLLM", "Ollama", "model provider configuration", "discovery"]
timestamp: 2026-12-04T17:37:08.765264+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'local-model-providers' skill documentation. This provides instructions on how to connect Hermes to local inference engines, specifically highlighting the use of Apple's `fm` CLI and the necessary YAML configuration structure.

## Facts
- Supports Apple Foundation Models (AFM 3) via `fm serve` on macOS 27+
- Compatible with llama.cpp, vLLM, and Ollama via OpenAI-compatible API
- Apple FM endpoint defaults to `POST /v1/chat/completions` and `GET /health`
- Hermes configuration requires adding provider details under the `providers:` key in `~/.hermes/config.yaml`
- Warning: Top-level `model.base_url` or `model.api_key` overrides will hijack provider routing

## Concepts
- local-inference
- OpenAI-compatible API
- Apple Foundation Models
- apple-fm
- llama.cpp
- vLLM
- Ollama
- model provider configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
