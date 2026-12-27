---
type: CommandRun
title: Test model_edit.py helper for config.yaml model switching
description: Verified idempotent model switching across local turboquant and cloud providers
resource: agentmemory://observation/obs_mta7e3uy_afcb13ef29f2
tags: ["YAML config editing", "model switching", "turboquant", "idempotent file edit", "commandrun"]
timestamp: 2026-08-26T14:42:55.111150+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The model_edit.py helper was tested end-to-end on a copy of config.yaml. It correctly switches between local turboquant models (14B and 27B) and cloud kilocode provider while preserving ollama_num_ctx across edits. Idempotency confirmed with a single model: key after repeated runs, and the resulting YAML re-parses cleanly.

## Facts
- Helper script at /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py edits ~/.hermes/config.yaml model section
- 14B test: set model to qwen3-14b-tq4, provider turboquant, base_url http://127.0.0.1:8000/v1, context_length 131072; ollama_num_ctx preserved at 65536
- 27B idempotent re-run: switched to Qwen3.8-27B-tq4-g64, context_length 262144; only one "model:" key remains (count=1)
- Cloud restore: set model to kilocode/tencent/hy3:free, provider kilocode, base_url "", context_length 128000; ollama_num_ctx still 65536
- YAML re-parse validated successfully with ruamel.yaml

## Concepts
- YAML config editing
- model switching
- turboquant
- idempotent file edit

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/tmp/g2.yaml`

_Importance: 5 · Confidence: 1_
