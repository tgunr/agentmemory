---
type: CommandRun
title: List Hermes AI profiles and configurations
description: Scanning /Users/davec/.hermes/profiles/ for model settings
resource: agentmemory://observation/obs_mupvrytm_8ded61235d76
tags: ["LLM profile management", "Model inference endpoints", "Local vs Remote model providers", "YAML configuration parsing", "commandrun"]
timestamp: 2026-10-01T18:41:47.525069+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The user executed a complex shell/python script to parse config.yaml files across multiple Hermes profiles. This identifies available LLM providers, default model identifiers, and their respective base URLs for the current environment.

## Facts
- Found 10 profiles: ai, cc, default, designer, develop, ollama, personal, ranch, shop, systems
- Providers used: nous, turboquant, kilocode
- Local models (turboquant) are hosted at http://127.0.0.1:8000/v1 or http://localhost:8000/v1
- Remote models (nous, kilocode) use inference-api.nousresearch.com or api.kilo.ai

## Concepts
- LLM profile management
- Model inference endpoints
- Local vs Remote model providers
- YAML configuration parsing

## Files
- `/Users/davec/.hermes/profiles/`

_Importance: 4 · Confidence: 1_
