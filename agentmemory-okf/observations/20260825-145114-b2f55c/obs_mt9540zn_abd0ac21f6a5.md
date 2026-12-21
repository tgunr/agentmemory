---
type: file_edit
title: Add turboquant8 provider to Ollama config
description: Hermes Ollama profile configuration YAML
resource: agentmemory://observation/obs_mt9540zn_abd0ac21f6a5
tags: ["YAML configuration", "Ollama provider configuration", "local LLM API endpoint", "configuration patch", "file_edit"]
timestamp: 2026-08-25T20:51:19.422435+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A patch edit was applied to the Hermes Ollama configuration YAML to add a new turboquant8 provider pointing to a local API at 127.0.0.1:8008/v1 with a qwen3-8b-tq4 model, plus a context_length entry under an existing Qwen3.8-27B-tq4-g64 model. The edit succeeded but carries a warning that the file was previously read with offset/limit pagination, so a full re-read is advised before future overwrites.

## Facts
- File modified: /Users/davec/.hermes/profiles/ollama/config.yaml
- Added provider entry "turboquant8" with API http://127.0.0.1:8008/v1 and api_key not-needed
- Added model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with context_length 131072
- Added context_length: 131072 under Qwen3.8-27B-tq4-g64 model entry
- Patch succeeded with lint status ok
- Warning: file was last read with offset/limit pagination; full re-read recommended before overwrite

## Concepts
- YAML configuration
- Ollama provider configuration
- local LLM API endpoint
- configuration patch

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
