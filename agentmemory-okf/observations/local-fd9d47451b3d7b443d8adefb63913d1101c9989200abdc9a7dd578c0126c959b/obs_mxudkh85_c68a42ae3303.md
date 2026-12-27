---
type: CommandRun
title: Ollama model check and pull for qwen3:1.7b and qwen3:0.6b
description: Terminal command verified/installed two local LLM models and listed all available Ollama models
resource: agentmemory://observation/obs_mxudkh85_c68a42ae3303
tags: ["Ollama", "local LLM models", "Qwen3", "model inventory", "commandrun"]
timestamp: 2026-12-19T12:10:02.933246+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

The agent ran a shell loop to ensure two small Qwen3 models were available locally via Ollama, pulling them only if absent. Both were already installed, and the full model inventory was printed, confirming the environment has a range of small, mid-size, and embedding models ready for local inference tasks.

## Facts
- Command checked whether qwen3:1.7b and qwen3:0.6b exist in the local Ollama registry (http://localhost:11434/api/tags) and pulled them if missing
- Both models were already present ("success" for each), so no pull was needed for these two
- ollama list output shows qwen3:0.6b (522 MB), qwen3:1.7b (1.4 GB), qwen3:8b (5.2 GB), qwen3-embedding:latest (4.7 GB), nomic-embed-text:latest (274 MB), mxbai-embed-large:latest (669 MB)
- Command exited with code 0 and no error

## Concepts
- Ollama
- local LLM models
- Qwen3
- model inventory

## Files
- `localhost:11434`

_Importance: 3 · Confidence: 1_
