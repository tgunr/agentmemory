---
type: FileRead
title: Read Hermes config.yaml lines 110-134
description: Read /Users/davec/.hermes/profiles/default/config.yaml at offset 110, limit 25
resource: agentmemory://observation/obs_mt9u5swx_b036ad7430b3
tags: ["configuration file", "LLM model configuration", "config.yaml", "fileread"]
timestamp: 2026-08-26T08:32:32.671528+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

Read a slice of the Hermes profile config file to inspect model configurations for llama.cpp and turboquant backends. The output is truncated at line 134 of 166, indicating more configuration remains below the security section header.

## Facts
- File path: /Users/davec/.hermes/profiles/default/config.yaml
- Read lines 110-134 of 166 total lines; file size 5685 bytes; truncated, continue at offset 135
- llama.cpp section: default_model llama3.2:3b, discover_models false, context_length 65536
- turboquant section: api http://127.0.0.1:8080/v1, api_key not-needed, default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- turboquant models: qwen3-14b-tq4 context_length 131072; Qwen3.8-27B-tq4-g64 context_length 262144
- _config_version: 38; agent: {}; security section about secret redaction begins at line 130

## Concepts
- configuration file
- LLM model configuration
- config.yaml

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
