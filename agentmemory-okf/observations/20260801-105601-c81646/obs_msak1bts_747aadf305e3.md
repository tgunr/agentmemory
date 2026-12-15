---
type: FileRead
title: Read Ollama Model Picker Context Filtering Reference
description: Documentation regarding context window limitations with Ollama
resource: agentmemory://observation/obs_msak1bts_747aadf305e3
tags: ["context window filtering", "Ollama API", "model discovery", "provider configuration", "fileread"]
timestamp: 2026-08-01T15:57:11.543746+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 5
confidence: 1
---
# Summary

The document explains why the Hermes model picker displays Ollama models with context windows smaller than 64K. It identifies the lack of metadata in the Ollama API as the root cause and provides configuration workarounds.

## Facts
- Ollama's `/v1/models` endpoint only returns model IDs and lacks context window metadata.
- The `fetch_api_models()` function in `hermes_cli/models.py` lacks context filtering during live probing.
- `agent/models_dev.py:list_agentic_models()` implements a 64K MINIMUM_CONTEXT_LENGTH filter.
- Users can bypass unfiltered model discovery by setting `discover_models: false` in provider configuration.

## Concepts
- context window filtering
- Ollama API
- model discovery
- provider configuration

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/references/ollama-model-picker-context-filtering.md`
- `hermes_cli/models.py`
- `agent/models_dev.py`
- `hermes_cli/model_switch.py`

_Importance: 5 · Confidence: 1_
