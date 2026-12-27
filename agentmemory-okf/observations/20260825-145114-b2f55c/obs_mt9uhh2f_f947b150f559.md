---
type: discovery
title: TurboQuant-MLX skill: install, convert, run guide for Apple Silicon
description: MLX implementation of Google's TurboQuant for local LLM quantization on Mac
resource: agentmemory://observation/obs_mt9uhh2f_f947b150f559
tags: ["MLX quantization", "TurboQuant", "Apple Silicon local LLM", "KV cache compression", "venv shebang trap", "HF snapshot incomplete error", "discovery"]
timestamp: 2026-08-26T08:41:37.188974+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

The skill documents how to install, convert, and run TurboQuant-MLX on Apple Silicon, covering two verified gotchas: broken shebangs after venv relocation (use python -m form) and incomplete HF snapshots (complete download over network). No HF token is available so only non-gated models like Qwen/Qwen2.5-0.5B can be used.

## Facts
- TurboQuant-MLX is an MLX implementation of Google's TurboQuant (arXiv:2504.19874), published as PyPI turboquant-mlx-full, importable as turboquant_mlx
- Repo located at /Users/davec/MCP_Local/turboquant-mlx; requires macOS Apple Silicon, Python 3.10+, 64GB RAM recommended for 20B+ models
- GOTCHA 1: moved venv breaks console-script shebangs (bad interpreter); use ./.venv/bin/python -m turboquant_mlx.<module> instead of bare scripts
- GOTCHA 2: incomplete HF snapshot causes IncompleteSnapshotError on save; fix by running snapshot_download over network then re-running convert
- No HF token configured on this machine; use non-gated repos like Qwen/Qwen2.5-0.5B instead of gated ones like meta-llama/Llama-3.2-1B
- Convert command: ./.venv/bin/python -m turboquant_mlx.convert --hf-path Qwen/Qwen2.5-0.5B --mlx-path <output> --bits 3 --group-size 64
- Converted models should be saved in a sibling dir outside the git repo (e.g., /Users/davec/MCP_Local/turboquant-mlx-work/)
- source .venv/bin/activate may NOT override pyenv shim; always invoke venv python by explicit path

## Concepts
- MLX quantization
- TurboQuant
- Apple Silicon local LLM
- KV cache compression
- venv shebang trap
- HF snapshot incomplete error

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`

_Importance: 5 · Confidence: 1_
