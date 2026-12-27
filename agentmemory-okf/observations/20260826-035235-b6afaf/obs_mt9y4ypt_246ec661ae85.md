---
type: CommandRun
title: Viewed _fetch_picker_live_models function in model_switch.py
description: grep and sed inspected lines 286-340 of hermes_cli/model_switch.py
resource: agentmemory://observation/obs_mt9y4ypt_246ec661ae85
tags: ["Python function inspection", "model discovery", "Ollama native catalog", "API header management", "commandrun"]
timestamp: 2026-08-26T10:23:51.998849+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

A terminal command used grep and sed to inspect the _fetch_picker_live_models function in model_switch.py, confirming its location at line 286 and viewing its implementation details. The function manages picker model discovery with support for native Ollama catalog and cached generic OpenAI-compatible catalog fallback, including authorization header handling. This is a routine code inspection with no modifications made.

## Facts
- Function _fetch_picker_live_models starts at line 286
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- Function signature: def _fetch_picker_live_models(api_key: str, api_url: str, native_catalog_provider: str, preserve_native_models: bool, headers: dict[str, str] | None = None, timeout: float = 5.0, api_mode: str | None = None) -> list[str] | None
- Docstring: Fetch picker models with native Ollama and cached generic discovery
- Imports from hermes_cli.models: _get_ollama_native_headers, _normalize_openai_base_url, cached_fetch_api_models, fetch_ollama_local_models, should_use_ollama_native_catalog
- Logic handles authorization header deduplication, native catalog provider selection, Ollama local model fetching, and cached generic OpenAI-compatible catalog fallback
- Command exit code was 0 with no errors

## Concepts
- Python function inspection
- model discovery
- Ollama native catalog
- API header management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 2 · Confidence: 1_
