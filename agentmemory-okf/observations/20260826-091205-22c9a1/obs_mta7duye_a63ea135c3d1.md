---
type: file_write
title: Create model_edit.py for Hermes config.yaml management
description: Python script to surgically edit model keys in YAML config
resource: agentmemory://observation/obs_mta7duye_a63ea135c3d1
tags: ["YAML config editing", "Hermes model block", "Python file manipulation", "file_write"]
timestamp: 2026-08-26T14:42:43.567840+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

A Python utility was written to surgically update the managed keys inside a Hermes config.yaml model block while preserving unrelated sub-keys. It locates the top-level model: section, overwrites default/provider/base_url/context_length, keeps other keys intact, and appends a new block at EOF if none exists. The file was created with directories, verified, and passed lint.

## Facts
- Wrote model_edit.py (2109 bytes) to /Users/davec/MCP_Local/turboquant-mlx-work/
- Script manages four keys: default, provider, base_url, context_length under top-level model: block
- Preserves other sub-keys like ollama_num_ctx and appends model: block at EOF if missing
- Lint status ok, directories created, file verified after write

## Concepts
- YAML config editing
- Hermes model block
- Python file manipulation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 5 · Confidence: 1_
