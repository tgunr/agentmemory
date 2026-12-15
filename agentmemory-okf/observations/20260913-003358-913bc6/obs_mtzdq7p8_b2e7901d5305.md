---
type: discovery
title: Explore Hermes profile configurations
description: Listing directories and inspecting config.yaml in ~/.hermes/profiles/
resource: agentmemory://observation/obs_mtzdq7p8_b2e7901d5305
tags: ["LLM provider configuration", "AI agent personalities", "Ollama", "Inference API", "discovery"]
timestamp: 2026-09-13T05:34:32.057294+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 5
confidence: 1
---
# Summary

The user inspected the ~/.hermes/profiles directory to understand the system's configuration. The discovery revealed multiple provider setups (Ollama, Apple FM, llama.cpp) and various agent personality definitions used by the Hermes CLI.

## Facts
- Profiles directory contains: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Personal profile uses Nous Research API (https://inference-api.nousresearch.com/v1) as base
- Ollama provider is configured at http://127.0.0.1:11434/v1 with many local models
- Apple FM provider is configured at http://localhost:8001/v1
- Llama.cpp provider is configured at http://127.0.0.1:8081/v1
- Personalities (agent personas) include catgirl, concise, creative, helpful, and hype

## Concepts
- LLM provider configuration
- AI agent personalities
- Ollama
- Inference API

## Files
- `~/.hermes/profiles/personal/config.yaml`

_Importance: 5 · Confidence: 1_
