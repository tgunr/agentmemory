---
type: Search
title: Search for model completion logic
description: Searching for references to model completions and API modes
resource: agentmemory://observation/obs_mrxfahb7_e00cf43aa22d
tags: ["model completions", "chat_completions", "api_mode", "token pricing", "runtime provider", "search"]
timestamp: 2026-07-23T11:23:20.225684+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 5
confidence: 1
---
# Summary

The search identified how the system handles model completion modes, pricing metadata, and API modes. This reveals the architecture for toggling between different model runtimes and how the system defaults to chat_completions.

## Facts
- Found 13 matches related to model completions and pricing
- Files involved include codex_runtime_switch.py, model_switch.py, runtime_provider.py, models.py, model_setup_flows.py, and auth.py
- `chat_completions` is used as a default `api_mode` in multiple locations
- Pricing structures involve `prompt` and `completion` tokens

## Concepts
- model completions
- chat_completions
- api_mode
- token pricing
- runtime provider

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/codex_runtime_switch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/runtime_provider.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_setup_flows.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/auth.py`

_Importance: 5 · Confidence: 1_
