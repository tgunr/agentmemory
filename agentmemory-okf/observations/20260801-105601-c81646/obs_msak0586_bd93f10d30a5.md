---
type: CommandRun
title: Listed locally available Ollama models
description: Inventory check of installed LLM models and their sizes
resource: agentmemory://observation/obs_msak0586_bd93f10d30a5
tags: ["Ollama", "local LLM models", "qwen3 long context", "model inventory", "local model管理", "commandrun"]
timestamp: 2026-08-01T15:56:16.361051+00:00
source: agentmemory
session_id: 20260801_105601_c81646
importance: 3
confidence: 1
---
# Summary

The agent queried the local Ollama instance to enumerate available models, revealing a large library including a recently pulled set of qwen3 128k-context variants alongside coding, embedding, vision, and custom bot models. This inventory informs model selection for subsequent inference tasks. The listing was truncated by the head -50 limit.

## Facts
- Command run: ollama list 2>&1 | head -50; echo "---EXIT: $?---"
- Recent (3 hours ago) models: qwen3:1.7b-128k (1.4 GB), qwen3:latest-128k (5.2 GB), qwen3:4b-128k (2.5 GB), qwen3:0.6b-128k (522 MB), qwen3:14b-128k (9.3 GB)
- A 128k-context variant set of qwen3 models (0.6b, 1.7b, 4b, latest, 14b) was pulled recently, suggesting long-context work
- Other notable local models: qwen3-coder:latest (18 GB), qwen3-embedding:latest (4.7 GB), qwen3-vl:8b (6.1 GB), gpt-oss:latest (13 GB), qwen3.6:35b-a3b (23 GB), north-mini-code-1.0:mlx-nvfp4 (19 GB), qwen2.5-coder:14b (9.0 GB), mistral:latest, devstral:latest (14 GB), ministral-3 variants, llama3.2:3b, phi3:mini
- Custom/local models present: laguna-xs-2.1:q4_K_M (20 GB), ornith:9b (5.6 GB), curious-bot:latest and ashley-bot:latest (7.1 GB each), HammerAI/mn-mag-mell-r1:12b-q4_K_M, gemma4:12b-mlx
- Output was truncated after stable-code:3b-code-q4_0

## Concepts
- Ollama
- local LLM models
- qwen3 long context
- model inventory
- local model管理

_Importance: 3 · Confidence: 1_
