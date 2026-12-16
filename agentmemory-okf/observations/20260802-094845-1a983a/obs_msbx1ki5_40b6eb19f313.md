---
type: discovery
title: Inspect Hermes AI Configuration
description: Reading ~/.hermes/profiles/ai/config.yaml
resource: agentmemory://observation/obs_msbx1ki5_40b6eb19f313
tags: ["LLM orchestration", "local inference", "MCP server", "context compression", "config.yaml", "discovery"]
timestamp: 2026-08-02T14:49:04.010517+00:00
source: agentmemory
session_id: 20260802_094845_1a983a
importance: 7
confidence: 1
---
# Summary

The agent inspected the system configuration to understand the model providers, local API endpoints, and memory settings. This reveals the environment relies on local llama.cpp and Apple FM instances for model inference.

## Facts
- Default model is llama3.2:3b provided via llamacpp at http://127.0.0.1:8081/v1
- Apple FM provider is configured at http://localhost:8001/v1
- Memory management is enabled via agentmemory MCP server
- Compression settings are active with a target ratio of 0.2
- External skills directory is located at /Users/davec/sources/hermes-knowledge/skills

## Concepts
- LLM orchestration
- local inference
- MCP server
- context compression
- config.yaml

## Files
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 7 · Confidence: 1_
