---
type: FileRead
title: Read Ollama config.yaml with model provider settings
description: First 40 of 1031 lines from /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mt9wgzcj_bf03deeae96f
tags: ["Ollama configuration", "local LLM provider settings", "model API endpoints", "fileread"]
timestamp: 2026-08-26T09:37:13.456667+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read the first 40 lines of the Ollama configuration YAML. The file defines model endpoints for local inference providers including turboquant, Apple FM, llama.cpp, and MacMLX, with various model names and context lengths. The read was truncated and more content remains at offset 41.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total lines: 1031, file size: 26328 bytes, truncated at line 40
- Main model config uses provider "turboquant", base_url http://localhost:8000/v1, context 131072
- Configured providers: apple-fm (localhost:8001), llamacpp (127.0.0.1:8081), macmlx (127.0.0.1:8000)
- All providers show api_key: not-needed
- llamacpp models include llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest, all with 65536 context

## Concepts
- Ollama configuration
- local LLM provider settings
- model API endpoints

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
