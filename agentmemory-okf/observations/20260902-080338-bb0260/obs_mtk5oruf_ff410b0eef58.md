---
type: FileRead
title: Read Hermes Configuration
description: Inspecting moa presets and skills configuration
resource: agentmemory://observation/obs_mtk5oruf_ff410b0eef58
tags: ["model orchestration", "moa presets", "configuration management", "LLM providers", "fileread"]
timestamp: 2026-09-02T13:52:55.279755+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

The user read a portion of the Hermes configuration file to understand the Model Orchestration Agent (MOA) presets and model provider settings. This reveals how different model mixes are configured and which models are currently enabled.

## Facts
- The 'moa' configuration contains multiple presets: 'default', 'free-mix', and 'all-free-cloud'.
- 'free-mix' preset is enabled and uses several free models from providers like nous, kilocode, xai, and openrouter.
- The 'default' preset uses openai-codex (gpt-5.5) and openrouter (deepseek-v4-pro).
- Aggregator for 'free-mix' is set to 'poolside/laguna-s-2.1:free' via 'nous' provider.
- Skills configuration includes 'external_dirs' pointing to ~/sources/hermes-knowledge/skills.

## Concepts
- model orchestration
- moa presets
- configuration management
- LLM providers

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
