---
type: discovery
title: turboquant-mlx-run skill: install/convert/run TurboQuant-MLX on Apple Silicon
description: Skill content retrieved via skill_view tool
resource: agentmemory://observation/obs_mt7axs7z_d59ea7b8a712
tags: ["TurboQuant-MLX", "MLX quantization", "Apple Silicon LLM", "venv shebang trap", "IncompleteSnapshotError", "discovery"]
timestamp: 2026-08-24T13:58:53.467293+00:00
source: agentmemory
session_id: 20260824_083600_abf6e8
importance: 5
confidence: 1
---
# Summary

Retrieved the turboquant-mlx-run skill documentation covering installation, conversion, and running of TurboQuant-MLX on Apple Silicon. The skill documents two verified gotchas: broken venv console-script shebangs after moving the repo (fixed by using the venv python module form) and IncompleteSnapshotError from incomplete HF snapshots (fixed by completing the snapshot over the network). No HF token is configured, so non-gated models like Qwen/Qwen2.5-0.5B must be used.

## Facts
- Skill name: turboquant-mlx-run, version 1.0.0
- MLX implementation of Google's TurboQuant (arXiv:2504.19874); PyPI package turboquant-mlx-full, importable as turboquant_mlx; upstream github.com/manjunathshiva/turboquant-mlx
- Repo at /Users/davec/MCP_Local/turboquant-mlx; converted models stored at /Users/davec/MCP_Local/turboquant-mlx-work outside the git repo
- GOTCHA 1: moved venv breaks console-script shebangs (bad interpreter); fix by invoking venv python module form, e.g. ./.venv/bin/python -m turboquant_mlx.convert
- GOTCHA 2: incomplete HF snapshot causes IncompleteSnapshotError on save() because snapshot_download(local_files_only=True) lacks metadata files; fix by completing snapshot over network then re-running convert
- No HF token configured on this machine; use non-gated repos, smallest verified: Qwen/Qwen2.5-0.5B
- Convert example: --hf-path Qwen/Qwen2.5-0.5B --mlx-path .../qwen2.5-0.5b-tq3 --bits 3 --group-size 64
- Requirements: macOS Apple Silicon, Python 3.10+, 64 GB RAM recommended for 20B+ models; dev build needs Xcode CLT + CMake 3.27+

## Concepts
- TurboQuant-MLX
- MLX quantization
- Apple Silicon LLM
- venv shebang trap
- IncompleteSnapshotError

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`
- `/Users/davec/MCP_Local/turboquant-mlx-work`

_Importance: 5 · Confidence: 1_
