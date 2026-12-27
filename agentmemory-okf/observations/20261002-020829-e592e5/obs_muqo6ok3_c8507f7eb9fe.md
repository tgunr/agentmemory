---
type: CommandRun
title: Inspected Hermes agent profile provider configurations
description: Ran python yaml inspection against default, ollama, and cc profiles in ~/.hermes
resource: agentmemory://observation/obs_muqo6ok3_c8507f7eb9fe
tags: ["LLM provider configuration", "Hermes agent profiles", "YAML config inspection", "Kilo AI gateway", "commandrun"]
timestamp: 2026-10-02T07:57:03.313387+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Inspected three Hermes agent profile YAML configs to compare provider keys and model settings. The cc profile demonstrates the working Kilo AI gateway integration, while default and ollama use local turboquant/llamacpp providers. The ollama profile additionally includes kanban orchestration settings.

## Facts
- default profile providers: llamacpp, turboquant; model qwen3-14b-tq4 via turboquant at http://127.0.0.1:8000/v1; no kilocode provider; no kanban config
- ollama profile providers: apple-fm, llamacpp, macmlx, rapidmlx, turboquant; model qwen3-14b-tq4 via turboquant at http://localhost:8000/v1; no kilocode provider; kanban enabled with dispatch_in_gateway True, auto_decompose True, failure_limit 2
- cc profile (working Kilo example) providers: apple-fm, llamacpp, ollama-launch; model kilo-auto/five via kilo provider at https://api.kilo.ai/api/gateway with api_mode chat_completions
- Command exited with code 0, no errors

## Concepts
- LLM provider configuration
- Hermes agent profiles
- YAML config inspection
- Kilo AI gateway

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
