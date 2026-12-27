---
type: CommandRun
title: Grep model discovery functions in model_switch.py
description: Searched hermes_cli/model_switch.py for provider model discovery and catalog logic
resource: agentmemory://observation/obs_mt9xzk15_a9cf150d974e
tags: ["model discovery", "custom_providers configuration", "provider models caching", "models.dev catalog", "commandrun"]
timestamp: 2026-08-26T10:19:39.686740+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Grep revealed the model discovery subsystem in model_switch.py: Hermes auto-discovers provider models, marks them with models_discovered:true or __discovered_model_catalog__ sentinels, persists them to custom_providers in config.yaml, and warms a disk cache (provider_models_cache.json) by fetching live /v1/models lists in background threads.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- list_provider_models imported at line 49
- __discovered_model_catalog__ sentinel used at line 95
- _entry_models_discovered() at lines 116-122 checks models_discovered flag for backward compatibility
- _save_discovered_models_to_config() at line 166 persists discovered models into custom_providers in config.yaml
- Discovery save logic at lines 211-244 handles legacy vs new discovered catalog flags
- Background cache warming fetches /v1/models for authenticated providers into provider_models_cache.json (lines 2244-2342)

## Concepts
- model discovery
- custom_providers configuration
- provider models caching
- models.dev catalog

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 5 · Confidence: 1_
