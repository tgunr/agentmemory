---
type: FileRead
title: Viewed skill: turboquant-mlx-run
description: Install, convert, and run TurboQuant-MLX on Apple Silicon
resource: agentmemory://observation/obs_mt79elff_98dda659749b
tags: ["TurboQuant-MLX", "MLX quantization", "Apple Silicon", "venv shebang trap", "HF snapshot download", "fileread"]
timestamp: 2026-08-24T13:15:58.584996+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

The agent viewed the turboquant-mlx-run skill, which documents how to install, convert, and run TurboQuant-MLX locally on this Mac. It records two verified gotchas (broken shebangs after venv move, incomplete HF snapshot save error) plus the need to use the explicit venv python path and non-gated models.

## Facts
- Skill turboquant-mlx-run covers TurboQuant-MLX (MLX impl of Google TurboQuant) on Apple Silicon/Metal
- Repo at /Users/davec/MCP_Local/turboquant-mlx; venv python at ./.venv/bin/python (Python 3.13.x)
- GOTCHA 1: moved venv breaks console-script shebangs; use module form ($VENV -m turboquant_mlx.*) instead of bare scripts; activate may not override pyenv shim
- GOTCHA 2: incomplete HF snapshot causes IncompleteSnapshotError on save; fix by running snapshot_download over network, then re-run convert
- No HF token configured, so gated repos (e.g. meta-llama/Llama-3.2-1B) fail; use non-gated Qwen/Qwen2.5-0.5B
- Convert output should go to sibling dir /Users/davec/MCP_Local/turboquant-mlx-work/ to avoid committing
- Convert example: $VENV -m turboquant_mlx.convert --hf-path Qwen/Qwen2.5-0.5B --mlx-path .../qwen2.5-0.5b-tq3 --bits 3 --group-size 64

## Concepts
- TurboQuant-MLX
- MLX quantization
- Apple Silicon
- venv shebang trap
- HF snapshot download

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`

_Importance: 4 · Confidence: 1_
