---
type: Search
title: Web search: local LLM model registry and discovery tools
description: Query returned OpenLLM and llauncher as relevant projects
resource: agentmemory://observation/obs_mt9wxoru_33431a1c4766
tags: ["local LLM inference gateway", "model registry SQLite", "GGUF MLX Safetensors discovery", "runtime auto-resolution", "OpenAI-compatible API", "llama-server endpoint manager", "JiT model swapping", "search"]
timestamp: 2026-08-26T09:50:12.898966+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

The search for "uplauncher model registry local LLM server discovery tool" returned two relevant projects: OpenLLM, a FastAPI-based control plane that scans local model directories, persists metadata in SQLite, and routes OpenAI-compatible requests across llama.cpp/mlx-lm/vLLM/Safetensors runtimes; and llauncher, a llama-server endpoint manager with JIT model swapping and MCP/UI support. These are potential reference implementations rather than an exact "uplauncher" match.

## Facts
- OpenLLM (Shubhampandeysp01/openllm): local model orchestration control plane with dynamic OpenAI-compatible inference gateway; recursively scans ./models for GGUF/MLX/Safetensors and registers metadata in SQLite (openllm.sqlite)
- OpenLLM exposes REST endpoints: /health, /scan, /models, /models/{id}, /models/{id}/compatibility, /models/{id}/settings, /active, /switch, /gateway/*, /scheduler/decision/*, plus /v1/models and /v1/chat/completions
- OpenLLM auto-resolves best runtime adapter (mlx-lm on Apple Silicon when prefer_mac_optimized, else vllm/llama.cpp) and supports per-request runtime override via query param
- llauncher (shanevcantwell/llauncher): llama-server model endpoint manager with just-in-time swapping, human UI, MCP and pi extension support
- Neither result directly named "uplauncher"; both are candidate local LLM server/model-registry discovery tools

## Concepts
- local LLM inference gateway
- model registry SQLite
- GGUF MLX Safetensors discovery
- runtime auto-resolution
- OpenAI-compatible API
- llama-server endpoint manager
- JiT model swapping

_Importance: 4 · Confidence: 1_
