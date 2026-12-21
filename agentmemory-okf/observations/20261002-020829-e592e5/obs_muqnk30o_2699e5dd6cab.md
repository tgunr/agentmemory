---
type: CommandRun
title: Inspect worker and cc profile model config blocks
description: Grep model/kanban sections in ~/.hermes profile configs
resource: agentmemory://observation/obs_muqnk30o_2699e5dd6cab
tags: ["profile configuration", "model provider config", "kanban configuration", "ollama context length", "chat_completions api mode", "commandrun"]
timestamp: 2026-10-02T07:39:28.965660+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

Inspected the model configuration blocks in the worker and cc profile configs under ~/.hermes. The worker profile uses provider kilocode with model kilo-auto/efficient and lacks a kanban section, while the cc template uses provider kilo with kilo-auto/free and explicit api_mode chat_completions plus a local ollama-launch provider. This clarifies per-profile provider/model divergence when editing profile configs.

## Facts
- profiles/worker/config.yaml model block (lines 1-5): base_url https://api.kilo.ai/api/gateway, default kilo-auto/efficient, ollama_num_ctx 65536, provider kilocode
- worker providers.kilocode: api https://api.kilo.ai/api/gateway, api_key ${KILOCODE_API_KEY}
- worker config has NO kanban: block
- profiles/cc/config.yaml (template) model block: base_url https://api.kilo.ai/api/gateway, default kilo-auto/free, ollama_num_ctx 65536, provider kilo, api_mode chat_completions
- cc providers.ollama-launch: api http://127.0.0.1:11434/v1
- worker and cc differ in default model, provider name, api_mode, and provider definitions

## Concepts
- profile configuration
- model provider config
- kanban configuration
- ollama context length
- chat_completions api mode

## Files
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
