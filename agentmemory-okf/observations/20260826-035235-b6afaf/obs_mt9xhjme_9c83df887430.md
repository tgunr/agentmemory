---
type: FileRead
title: Partial Ollama profile config read
description: Read lines 11-22 of /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9xhjme_9c83df887430
tags: ["Ollama profile configuration", "llama.cpp OpenAI-compatible API", "model default and discovery settings", "fileread"]
timestamp: 2026-08-26T10:05:39.347838+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

This was a partial read of an Ollama profile configuration file. It reveals two provider entries with different model discovery and default model settings, useful for understanding local LLM routing but not the full configuration.

## Facts
- Read /Users/davec/.hermes/profiles/ollama/config.yaml with offset 11 and limit 12; output covers lines 11-22 of 1006 total lines and is truncated.
- File size is 24,836 bytes; the tool indicates continuation with offset=23.
- The Apple FM provider has default_model: system, discover_models: true, name: Apple FM, and models: [system].
- The llama.cpp provider has api: http://127.0.0.1:8081/v1, api_key: not-needed, default_model: qwen3:14b, discover_models: false, name: llama.cpp, and a models section beginning at line 23 that was not shown.

## Concepts
- Ollama profile configuration
- llama.cpp OpenAI-compatible API
- model default and discovery settings

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 2 · Confidence: 1_
