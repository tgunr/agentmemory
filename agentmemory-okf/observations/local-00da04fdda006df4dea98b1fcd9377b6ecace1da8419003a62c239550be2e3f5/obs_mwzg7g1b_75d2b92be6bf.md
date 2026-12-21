---
type: FileRead
title: Read Hermes config model provider sections
description: Read lines 940-1024 of ~/.hermes/config.yaml, including llama.cpp, Ollama, TurboQuant, and start of quick_commands
resource: agentmemory://observation/obs_mwzg7g1b_75d2b92be6bf
tags: ["Hermes configuration", "Ollama API", "llama.cpp model context lengths", "TurboQuant MLX", "quick_commands", "fileread"]
timestamp: 2026-11-27T20:43:02.255838+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 2
confidence: 1
---
# Summary

The agent read a large Hermes configuration file to inspect local model provider settings. The observed section defines multiple model backends and a long list of available Ollama models, which helps clarify available inference endpoints and defaults.

## Facts
- The file has 1349 lines and this read returned lines 940-1024 with truncation; the next offset is 1025.
- The llama.cpp provider defines context_length 65536 for llama3.2:3b, qwen3-coder:18b, and qwen3:14b.
- ollama-launch uses API http://192.168.88.7:11434/v1 with default_model gemma3:4B and discover_models true.
- ollama-launch.models lists many local models, including gemma3:4B, phonon:latest, nimble:latest, qwen3-embedding:latest, llama3.2:3b, multiple qwen3/qwen2.5-coder/deepseek-r1/llama3.1/mistral models, embedding models, and vision models such as llava.
- turboquant uses API http://127.0.0.1:8000/v1, api_key not-needed, context_length 131072, default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, and discover_models true.
- The configuration continues with quick_commands beginning at line 1023.

## Concepts
- Hermes configuration
- Ollama API
- llama.cpp model context lengths
- TurboQuant MLX
- quick_commands

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
