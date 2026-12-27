---
type: CommandRun
title: Inspected Hermes profile model and kanban config
description: Scanned nine ~/.hermes profiles for model settings and kanban keys
resource: agentmemory://observation/obs_muqmiz0a_5ada95ce3183
tags: ["Hermes agent profiles", "YAML config model defaults", "provider gateway base_url", "kanban config keys", "commandrun"]
timestamp: 2026-10-02T07:10:37.495933+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

The command checked each Hermes profile config under ~/.hermes/profiles for model defaults, providers, base URLs, and kanban-related keys. It showed mixed provider routing and that most profiles except ai and default include a kanban key, useful for understanding profile-specific routing and feature availability.

## Facts
- Python interpreter used: /Users/davec/.hermes/hermes-agent/.venv/bin/python3
- Profiles checked: ai cc default designer ollama personal ranch shop systems
- ai profile: default model tencent/hy3:free, provider nous, base_url https://inference-api.nousresearch.com/v1; kanban keys NONE
- cc profile: base_url https://api.kilo.ai/api/gateway, default model kilo-auto/free, provider kilo; kanban keys include kanban
- default profile: default model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider turboquant, base_url http://127.0.0.1:8000/v1; kanban keys NONE
- designer profile: default model kilo-auto/efficient, provider kilocode, base_url https://api.kilo.ai/api/gateway; kanban keys include kanban
- ollama profile: base_url http://localhost:8000/v1, default model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider turboquant; kanban keys include kanban
- personal profile: base_url https://inference-api.nousresearch.com/v1, default model tencent/hy3:free, provider nous; kanban keys include kanban
- ranch profile: default model kilo-auto/balanced, provider kilocode, base_url https://api.kilo.ai/api/gateway; kanban keys include kanban
- shop profile: base_url https://inference-api.nousresearch.com/v1, default model tencent/hy3:free, provider nous; kanban keys include kanban
- systems profile: base_url https://api.kilo.ai/api/gateway, default model kilo-auto/efficient, provider kilocode; kanban keys include kanban

## Concepts
- Hermes agent profiles
- YAML config model defaults
- provider gateway base_url
- kanban config keys

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/designer/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
