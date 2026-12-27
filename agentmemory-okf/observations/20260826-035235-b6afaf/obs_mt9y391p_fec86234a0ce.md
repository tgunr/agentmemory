---
type: FileRead
title: Read model_switch.py endpoint discovery logic
description: Lines 3380-3456 of /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
resource: agentmemory://observation/obs_mt9y391p_fec86234a0ce
tags: ["model endpoint discovery", "live model probing", "cached API model fetching", "Hermes CLI model switching", "fileread"]
timestamp: 2026-08-26T10:22:32.072994+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a section of model_switch.py containing the model discovery and probing logic for the Hermes CLI model picker. The code evaluates whether an endpoint is current, decides whether live probing is permitted, fetches live models for Ollama/custom providers, falls back to cached models when appropriate, and appends endpoint results to a list. This is core model catalog resolution logic.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- Read offset 3380, limit 100 lines
- _ep_is_current determined by slug norm equality, alias match, or custom provider base URL match
- _probe_live requires _discovery_allowed, api key or no explicit models, and _can_probe_custom_provider
- Live models fetched via _fetch_picker_live_models for ollama or custom:ollama providers
- Fallback to cached_fetch_api_models with cache_only=True when discovery allowed but not probing
- Both fetch paths wrapped in try/except with pass on failure
- Results appended with slug, name, is_current, is_user_defined, models, total_models fields

## Concepts
- model endpoint discovery
- live model probing
- cached API model fetching
- Hermes CLI model switching

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 4 · Confidence: 1_
