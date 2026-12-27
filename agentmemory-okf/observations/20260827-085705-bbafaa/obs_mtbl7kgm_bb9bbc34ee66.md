---
type: CommandRun
title: System status check: RAM, TurboQuant workspace, Ollama, TQ API
description: macOS terminal diagnostic of local MLX inference stack
resource: agentmemory://observation/obs_mtbl7kgm_bb9bbc34ee66
tags: ["Ollama", "MLX", "TurboQuant", "TQ API", "VM statistics", "GGUF quantization", "commandrun"]
timestamp: 2026-08-27T13:57:30.834696+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command checked available RAM, listed the TurboQuant MLX workspace directory, queried Ollama's /api/tags, and probed the TQ inference API on port 8000. The output confirms multiple Qwen3 GGUF models are loaded in Ollama and a local MLX-serving TQ endpoint is exposing Qwen3.5-4B/9B plus a local qwen3-8b-tq4 model. This establishes the local inference stack layout for model switching and evaluation work.

## Facts
- vm_stat shows 5477 free pages, 278827 active, 271872 inactive, 6203 speculative at 16384-byte page size
- /Users/davec/MCP_Local/turboquant-mlx-work/ contains benchmark/, evaluate_local.py, llama-1b-eval-local.json, llama-3.2-1b-tq3/, model_edit.py, push_tq_cmds.py, qwen3-14b-tq4/
- Ollama hosts qwen3-coder-python:128k (30.5B Q4_K_M), qwen3:latest-128k (8.2B), qwen3:14b-128k (14.8B), qwen3:4b-128k (4.0B), qwen3:1.7b-128k, all GGUF Q4_K_M with 40960 context
- TQ API on localhost:8000 lists mlx-community/Qwen3.5-4B-MLX-4bit, mlx-community/Qwen3.5-9B-4bit, and local /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4

## Concepts
- Ollama
- MLX
- TurboQuant
- TQ API
- VM statistics
- GGUF quantization

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/`
- `/Users/davec/MCP_Local/turboquant-mlx-work/evaluate_local.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/llama-1b-eval-local.json`

_Importance: 4 · Confidence: 1_
