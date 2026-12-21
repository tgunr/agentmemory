---
type: CommandRun
title: Inspected Hermes AI model and provider configuration
description: Ran Python script to parse YAML configs under ~/.hermes
resource: agentmemory://observation/obs_mtk4m7cf_e7e0e89e54d8
tags: ["YAML configuration parsing", "LLM provider configuration", "Ollama local model server", "Hermes AI config", "commandrun"]
timestamp: 2026-09-02T13:22:55.786798+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

A Python script was executed to inspect Hermes AI configuration YAML files, printing model defaults and matching provider entries. The main config uses kilocode as the default provider with an Ollama local provider fallback. The ai and cc profiles override the model default to nous-hosted models while keeping local Ollama providers. The output was truncated before completion.

## Facts
- Command: python3 script reading ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml
- Main config model: default kilo-auto/efficient, provider kilocode, base_url https://api.kilo.ai/api/gateway, context_length 131072
- Main config ollama-launch provider: api http://127.0.0.1:11434/v1, default_model gemma4:12b-mlx, discover_models false, ~60 models listed
- Main config kilocode provider: api https://api.kilo.ai/api/gateway, default_model kilo-auto/efficient, models kilo-auto/free/balanced/efficient with context_length 65536
- Profile ai model: default tencent/hy3:free, provider nous, base_url https://inference-api.nousresearch.com/v1
- Profile ai ollama-launch provider: default_model codestral:latest, discover_models false, 18 models with context_length 65536
- Profile cc model: default poolside/laguna-s-2.1:free, provider nous, base_url https://inference-api.nousresearch.com/v1
- Profile cc ollama-launch provider: default_model qwen2.5-coder:14b, discover_models true (output truncated)
- Output truncated after profile cc section

## Concepts
- YAML configuration parsing
- LLM provider configuration
- Ollama local model server
- Hermes AI config

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
