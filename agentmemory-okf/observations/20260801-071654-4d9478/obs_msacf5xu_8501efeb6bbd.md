---
type: FileRead
title: Read Ollama Provider Configuration Template
description: Examining configuration structure for Hermes Ollama provider
resource: agentmemory://observation/obs_msacf5xu_8501efeb6bbd
tags: ["LLM provider configuration", "Context window management", "Ollama API", "Model parameter tuning", "YAML configuration template", "fileread"]
timestamp: 2026-08-01T12:24:00.205653+00:00
source: agentmemory
session_id: 20260801_071654_4d9478
importance: 3
confidence: 1
---
# Summary

The agent read the YAML template used for configuring the Ollama provider in Hermes. This file provides the necessary schema and example model lists (including high-context Qwen3 variants) for users to set up their local LLM environment.

## Facts
- Template defines model parameters including api_key, base_url, and context_length
- Uses 'ollama-launch' provider type with API endpoint http://127.0.0.1:11434/v1
- discover_models is set to false to prevent context length misreporting
- Supports extended Qwen3 variants (e.g., qwen3:4b-128k) requiring manual 'ollama create' with num_ctx
- Includes auxiliary compression model configuration using qwen2.5-coder:14b

## Concepts
- LLM provider configuration
- Context window management
- Ollama API
- Model parameter tuning
- YAML configuration template

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/ollama-provider-troubleshooting/templates/ollama-profile-config.yaml`

_Importance: 3 · Confidence: 1_
