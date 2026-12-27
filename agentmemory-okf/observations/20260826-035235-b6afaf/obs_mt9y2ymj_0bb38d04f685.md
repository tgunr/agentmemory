---
type: FileRead
title: Read model_switch.py endpoint group logic
description: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py lines 3300-3365
resource: agentmemory://observation/obs_mt9y2ymj_0bb38d04f685
tags: ["endpoint group model discovery", "api_mode wire protocol", "allowlist vs context_length metadata", "OpenAI curated model fallback", "fileread"]
timestamp: 2026-08-26T10:22:18.566138+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read a section of model_switch.py that builds endpoint groups and decides whether to probe live /models lists or fall back to curated model lists. The code distinguishes allowlists from per-model metadata and implements OpenAI-specific fallback behavior, which matters for model catalog discovery and caching correctness.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- Read offset 3300, limit 80; content shows ep_groups dict construction with slug, name, api_url, models, has_explicit_models, ep_cfg, api_mode, raw_names, aliases
- Models are aggregated across group members preserving order, deduplicated
- _models_config_is_allowlist distinguishes allowlist-shaped models: from singular default_model/model and dict-shaped context_length metadata
- OpenAI curated fallback applies when api_url host matches api.openai.com and models_list is empty
- Discovery policy: always probe with api_key; skip probe without api_key when allowlist-shaped models present; probe for dict-shaped metadata and bare local endpoints

## Concepts
- endpoint group model discovery
- api_mode wire protocol
- allowlist vs context_length metadata
- OpenAI curated model fallback

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 5 · Confidence: 1_
