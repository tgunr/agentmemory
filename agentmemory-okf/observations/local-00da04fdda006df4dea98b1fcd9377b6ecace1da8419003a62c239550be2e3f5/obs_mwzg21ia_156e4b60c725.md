---
type: CommandRun
title: List local Ollama models
description: Querying Ollama API via curl
resource: agentmemory://observation/obs_mwzg21ia_156e4b60c725
tags: ["Ollama API", "LLM model inspection", "GGUF", "DeepSeek-R1", "llama.cpp", "commandrun"]
timestamp: 2026-11-27T20:38:50.146604+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 3
confidence: 1
---
# Summary

The user executed a curl command to inspect the currently loaded models in the local Ollama instance. The output confirms that a 14.8B parameter DeepSeek-R1 distilled Qwen model is active and running via llama.cpp.

## Facts
- Ollama API endpoint http://localhost:11434/api/ps returned 1 model
- Model name: DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest
- Model architecture: qwen2 (family)
- Parameter size: 14.8B
- Format: gguf
- Runner: llamacpp

## Concepts
- Ollama API
- LLM model inspection
- GGUF
- DeepSeek-R1
- llama.cpp

_Importance: 3 · Confidence: 1_
