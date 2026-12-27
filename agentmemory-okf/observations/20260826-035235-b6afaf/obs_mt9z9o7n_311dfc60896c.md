---
type: discovery
title: TurboQuant-MLX skill viewed: Apple Silicon quantization workflow
description: skill_view for turboquant-mlx-run
resource: agentmemory://observation/obs_mt9z9o7n_311dfc60896c
tags: ["MLX quantization", "TurboQuant-MLX", "Apple Silicon", "venv shebang fix", "HF snapshot completion", "local LLM inference", "discovery"]
timestamp: 2026-08-26T10:55:31.281715+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The turboquant-mlx-run skill was viewed, revealing a complete workflow for installing, converting, and running TurboQuant-MLX (Google's MLX quantization implementation) on Apple Silicon. The skill documents two verified gotchas: broken console-script shebangs when a venv is moved (fixed by invoking the venv python module form) and IncompleteSnapshotError from incomplete HF snapshots (fixed by completing the snapshot over the network). It also notes that no HF token is configured, so non-gated models like Qwen/Qwen2.5-0.5B should be used.

## Facts
- Skill name: turboquant-mlx-run, version 1.0.0, installs/converts/runs TurboQuant-MLX on Apple Silicon
- PyPI package: turboquant-mlx-full, importable as turboquant_mlx; upstream: github.com/manjunathshiva/turboquant-mlx
- Tags: mlx, quantization, llm, apple-silicon, turboquant, local-models
- Requirements: macOS Apple Silicon, Python 3.10+, 64 GB RAM recommended for 20B+ models
- GOTCHA 1: moved venv breaks console-script shebangs (bad interpreter); fix: use $VENV -m turboquant_mlx.plan/convert/generate/serve/serve_vlm/evaluate instead of bare scripts
- GOTCHA 2: incomplete HF snapshot causes IncompleteSnapshotError on save(); fix: run snapshot_download over network, then re-run convert
- No HF token on this machine; gated repos (e.g. meta-llama/Llama-3.2-1B) fail; verified non-gated model: Qwen/Qwen2.5-0.5B
- Repo path: /Users/davec/MCP_Local/turboquant-mlx; work dir: /Users/davec/MCP_Local/turboquant-mlx-work

## Concepts
- MLX quantization
- TurboQuant-MLX
- Apple Silicon
- venv shebang fix
- HF snapshot completion
- local LLM inference

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`

_Importance: 5 · Confidence: 1_
