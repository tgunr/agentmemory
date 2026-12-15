---
type: CommandRun
title: List Local Ollama Models
description: Querying Ollama API via curl
resource: agentmemory://observation/obs_mwzg1nx8_e19cc1db7d5a
tags: ["Ollama API", "LLM quantization", "GGUF", "qwen2", "llama.cpp", "commandrun"]
timestamp: 2026-11-27T20:38:32.540700+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 3
confidence: 1
---
# Summary

The user executed a curl command against the local Ollama API to inspect available models. This confirmed the presence of a quantized DeepSeek-R1 model based on Qwen2.

## Facts
- Ollama is running on localhost:11434
- One model available: DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest
- Model architecture is qwen2 with 14.8B parameters
- Model format is gguf
- Context length is 32768
- Runner used is llama.cpp

## Concepts
- Ollama API
- LLM quantization
- GGUF
- qwen2
- llama.cpp

_Importance: 3 · Confidence: 1_
