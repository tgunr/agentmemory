---
type: FileRead
title: Read should_use_ollama_native_catalog in models.py
description: Lines 3162-3201 of hermes_cli/models.py
resource: agentmemory://observation/obs_mt9y5un7_b1db484125ed
tags: ["Ollama native catalog detection", "Model discovery endpoint selection", "Provider routing logic", "fileread"]
timestamp: 2026-08-26T10:24:33.377313+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read the should_use_ollama_native_catalog function which decides whether to probe Ollama's local /api/tags endpoint for model discovery versus the OpenAI-compatible /models path. The function normalizes "ollama" to "custom" for runtime chat but uses /api/tags for discovery when the caller explicitly requests Ollama, the base URL matches configured ollama.base_url, or an ambiguous custom URL on Ollama's default local port serves /api/tags. Read was truncated and continues at offset 3202.

## Facts
- Function should_use_ollama_native_catalog(provider, base_url, headers=None) -> bool at line 3162
- Returns True when model discovery should use local Ollama /api/tags instead of OpenAI-compatible /models probe
- Excludes known non-local providers: openrouter, nous, anthropic, openai, openai-codex, gemini, ollama-cloud
- Excludes hosts matching ollama.com or *.ollama.com
- Returns True when requested provider is "ollama" with a valid root URL
- File is 7039 lines, 283500 bytes; read was truncated at line 3201, hint: use offset=3202 to continue

## Concepts
- Ollama native catalog detection
- Model discovery endpoint selection
- Provider routing logic

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models.py`

_Importance: 5 · Confidence: 1_
