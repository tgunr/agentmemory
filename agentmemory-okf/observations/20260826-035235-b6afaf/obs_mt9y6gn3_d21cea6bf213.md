---
type: FileRead
title: Ollama provider auto-detection logic in models.py
description: Read lines 3202-3231 of 7039 from Hermes CLI models file
resource: agentmemory://observation/obs_mt9y6gn3_d21cea6bf213
tags: ["Ollama provider detection", "local LLM provider matching", "provider configuration", "fileread"]
timestamp: 2026-08-26T10:25:01.884947+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read a section of models.py containing Ollama provider auto-detection and validation logic. The code checks configured Ollama base URLs against a root path, probes local Ollama models on mismatch, and validates provider names against a local-like provider set. Special cases return True for custom:ollama and -ollama suffixed providers. The file is large and this read was truncated, with more content available at offset 3232.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/models.py
- File size: 283500 bytes, 7039 total lines
- Read offset 3202, limit 30, truncated; next offset is 3232
- Logic retrieves Ollama provider config via _get_provider_config_dict("ollama")
- Checks base_url, api, and url config keys to determine configured base URL
- Uses _same_ollama_native_root(root, configured_base) to compare paths
- Calls probe_ollama_local_models(root, timeout=0.5, headers=headers) when base mismatch
- Local-like providers set: "", "custom", "local", "llamacpp", "llama.cpp", "llama-cpp", "vllm"
- Returns True for requested == "custom:ollama" or requested ending with "-ollama"
- Returns False if requested provider not in local-like set and doesn't start with "custom:"

## Concepts
- Ollama provider detection
- local LLM provider matching
- provider configuration

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models.py`

_Importance: 5 · Confidence: 1_
