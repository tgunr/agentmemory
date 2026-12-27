---
type: FileRead
title: list_authenticated_providers function in model_switch.py
description: Read lines 2565-2647 of model_switch.py showing provider credential detection and curated model listing
resource: agentmemory://observation/obs_mt9ybg9v_0cc28b0c4085
tags: ["provider authentication", "curated model lists", "disk cache invalidation", "model_switch.py", "fileread"]
timestamp: 2026-08-26T10:28:54.685211+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a section of model_switch.py containing the list_authenticated_providers function, which detects which providers have credentials and lists their curated agent models. The function manages disk-based model caches, supports forced refreshes to bypass stale 1h caches, and deduplicates provider slugs case-insensitively. This is core logic for provider selection and model listing in the Hermes CLI.

## Facts
- Read /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py at offset 2565, limit 100
- list_authenticated_providers defined at line 2571 with 12 parameters including force_fresh_nous_tier, refresh, probe_custom_providers, excluded_providers
- Returns List[dict] with slug, name, is_current, is_user_defined, models, total_models, source keys
- Only includes providers with API keys set or user-defined endpoints; uses curated OPENROUTER_MODELS/_PROVIDER_MODELS, not full models.dev catalog
- refresh param clears provider_models_cache.json disk cache via clear_provider_models_cache() to avoid stale 1h cache hiding live-only models
- seen_slugs set uses lowercase normalization to catch case variants (referencing issue #9545)
- Imports from agent.models_dev, hermes_cli.auth (PROVIDER_REGISTRY), and hermes_cli.models modules

## Concepts
- provider authentication
- curated model lists
- disk cache invalidation
- model_switch.py

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 4 · Confidence: 1_
