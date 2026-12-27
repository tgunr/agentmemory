---
type: FileRead
title: Read TurboQuant-MLX project brief notes
description: /Users/davec/MCP_Local/turboquant-mlx/notes/brief.md
resource: agentmemory://observation/obs_mt935ok1_77d02b6ba4a0
tags: ["MLX (Apple Silicon ML framework)", "TurboQuant weight and KV-cache quantization", "Hadamard rotation + Lloyd-Max codebooks", "MoE expert streaming / paging from disk", "PyPI package turboquant-mlx-full", "venv relocation and broken shebangs", "fileread"]
timestamp: 2026-08-25T19:56:37.389142+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Read the living project brief for TurboQuant-MLX, which documents an MLX-based implementation of Google's TurboQuant for on-device LLM compression on Apple Silicon. The brief covers model support, quantization specs, installation, workflow, and environment quirks including a moved venv with broken console-script shebangs.

## Facts
- TurboQuant-MLX is an MLX implementation of Google's TurboQuant (arXiv:2504.19874) for Apple Silicon, compressing LLM weights at convert time and KV cache at run time using Hadamard rotation + Lloyd-Max codebooks.
- Supports dense models (LLaMA, Qwen, Mistral), MoE models (GPT-OSS, Qwen-MoE, Qwen3-235B, DeepSeek-V2/V3, Nemotron, Laguna, Kimi K3), Mamba/attention hybrids (Nemotron-3), and multimodal VLMs (Muse Glimmer, Qwen3.8, DiffusionGemma).
- Expert streaming (v0.4.0) pages router-selected MoE experts from disk per token to run models larger than RAM.
- Verified environment: venv at /Users/davec/MCP_Local/turboquant-mlx/.venv, Python 3.13.9, MLX + mlx-lm + mlx-vlm installed; all 6 CLI modules import.
- PyPI package is turboquant-mlx-full (importable as turboquant_mlx); OpenAI-compatible local server is turboquant-serve.
- macOS Apple Silicon M1-M4, Python 3.10+, 64 GB unified RAM recommended for 20B+ models.
- Dev build requires Xcode Command Line Tools + CMake 3.27+; published package JIT-compiles Metal kernels via MLX.
- .venv was moved from /Volumes/AI/turboquant-mlx, so console-script shebangs are broken; must activate venv and call modules via python -m or venv python path.
- 48 tests on clean checkout; KV tests require mlx-lm>=0.31.3.

## Concepts
- MLX (Apple Silicon ML framework)
- TurboQuant weight and KV-cache quantization
- Hadamard rotation + Lloyd-Max codebooks
- MoE expert streaming / paging from disk
- PyPI package turboquant-mlx-full
- venv relocation and broken shebangs

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/notes/brief.md`

_Importance: 5 · Confidence: 1_
