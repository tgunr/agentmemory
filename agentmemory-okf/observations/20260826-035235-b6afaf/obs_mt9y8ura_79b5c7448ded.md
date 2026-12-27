---
type: CommandRun
title: Found all references to list_provider_models function
description: grep search across hermes-agent codebase
resource: agentmemory://observation/obs_mt9y8ura_79b5c7448ded
tags: ["list_provider_models", "model catalog", "function mocking/patching", "commandrun"]
timestamp: 2026-08-26T10:26:53.488305+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A grep command located the definition and all usages of list_provider_models across the hermes-agent codebase. The function is a core model catalog lookup used in model switching logic and is extensively mocked in tests, indicating it's a key dependency in the provider model listing flow.

## Facts
- list_provider_models is defined at agent/models_dev.py:1269
- Imported and called in hermes_cli/model_switch.py at lines 49, 1142, 1741
- Mocked/patched in 9 test files including test_model_switch_opencode_anthropic.py, test_ollama_cloud_auth.py, test_user_providers_model_switch.py
- Referenced in docstring at agent/models_dev.py:1348 regarding allow_network default

## Concepts
- list_provider_models
- model catalog
- function mocking/patching

## Files
- `/Users/davec/.hermes/hermes-agent/agent/models_dev.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 5 · Confidence: 1_
