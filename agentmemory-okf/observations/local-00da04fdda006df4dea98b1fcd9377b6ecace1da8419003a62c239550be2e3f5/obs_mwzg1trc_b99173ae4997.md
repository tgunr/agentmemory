---
type: CommandRun
title: List Ollama models
description: Querying local Ollama API via curl
resource: agentmemory://observation/obs_mwzg1trc_b99173ae4997
tags: ["Ollama API", "LLM quantization", "gguf", "DeepSeek-R1", "commandrun"]
timestamp: 2026-11-27T20:38:40.104455+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 2
confidence: 1
---
# Summary

The user executed a curl command against the local Ollama API to inspect available models. The output confirms the presence of a 14B DeepSeek-R1 distilled model running via llama.cpp.

## Facts
- Running model: DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest
- Model size: ~9.85 GB
- Format: gguf (qwen2 family)
- Context length: 32768
- Runner: llamacpp

## Concepts
- Ollama API
- LLM quantization
- gguf
- DeepSeek-R1

_Importance: 2 · Confidence: 1_
