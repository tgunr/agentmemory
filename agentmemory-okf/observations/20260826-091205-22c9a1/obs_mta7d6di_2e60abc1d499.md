---
type: CommandRun
title: Test YAML model config edit on global config
description: Ran model_edit.py against ~/.hermes/config.yaml copy to verify model block replacement
resource: agentmemory://observation/obs_mta7d6di_2e60abc1d499
tags: ["YAML configuration editing", "model block replacement", "context length configuration", "config merge vs replace", "commandrun"]
timestamp: 2026-08-26T14:42:11.682054+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A terminal command tested a Python helper script that edits YAML model configuration. The script successfully replaced the default model path and added provider/base_url/context_length fields, but the diff reveals that ollama_num_ctx: 65536 was removed rather than preserved as the test comment suggested it should be. This indicates the helper script replaces the entire model block rather than merging fields.

## Facts
- Copied ~/.hermes/config.yaml to /tmp/g1.yaml for testing
- Ran /tmp/model_edit.py with model path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider turboquant, base_url http://127.0.0.1:8000/v1, context_length 131072
- Resulting model block: default changed to new path, provider turboquant, base_url set, context_length 131072
- Diff shows original ollama_num_ctx: 65536 was removed and replaced with context_length: 131072
- Exit code was 0, no errors

## Concepts
- YAML configuration editing
- model block replacement
- context length configuration
- config merge vs replace

## Files
- `/Users/davec/.hermes/config.yaml`
- `/tmp/g1.yaml`
- `/tmp/model_edit.py`

_Importance: 5 · Confidence: 1_
