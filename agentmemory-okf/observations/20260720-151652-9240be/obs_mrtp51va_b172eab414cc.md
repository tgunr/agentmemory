---
type: CommandRun
title: Listed Ollama local models via API
description: Queried http://127.0.0.1:11434/api/tags to enumerate available local LLMs
resource: agentmemory://observation/obs_mrtp51va_b172eab414cc
tags: ["Ollama", "local LLM inference", "/api/tags endpoint", "model inventory", "code generation models", "commandrun"]
timestamp: 2026-07-20T20:47:58.387470+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The agent probed the local Ollama server to discover which models are installed and available for inference. This inventory matters for choosing an appropriate local model for coding or general tasks without relying on remote APIs.

## Facts
- Command used curl against http://127.0.0.1:11434/api/tags piped to python3 to parse the JSON and print each model name
- Command exited with code 0 and no error; Ollama service is reachable on localhost:11434
- Model list includes coding-focused models: qwen3-coder:latest, qwen2.5-coder (1.5b/3b/7b/14b/latest), devstral:latest, deepcoder:latest, codestral:latest, stable-code:3b-code-q4_0, starcoder2:15b-instruct-v0.1-q4_K_S, deepseek-coder-v2:16b-lite-base-q8_0, mistral:latest
- General models include qwen3:latest, qwen3.5:latest, qwen3.6:27b-mlx, gemma4:12b-mlx, gemma3:12b, llama3.1:latest, llama3.2:latest, phi4:latest, ministral-3 variants, exaone-deep:latest
- Embedding models present: qwen3-embedding:latest, mxbai-embed-large:latest, embeddinggemma:latest, nomic-embed-text:latest
- Multimodal models present: llava:latest, llava:13b, qwen3-vl:8b, minicpm-v:latest, dimavz/whisper-tiny:latest
- Several uncensored/finetuned variants exist (wizardlm-uncensored, dolphin-llama3, dolphin-mistral, rolandroland/llama3.1-uncensored, etc.)

## Concepts
- Ollama
- local LLM inference
- /api/tags endpoint
- model inventory
- code generation models

_Importance: 4 · Confidence: 1_
