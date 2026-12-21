---
type: CommandRun
title: Check Ollama loaded models via /api/ps
description: Curl to localhost:11434/api/ps piped through python3 -m json.tool
resource: agentmemory://observation/obs_mwzg8c1i_3a0230e536db
tags: ["Ollama API /api/ps", "local LLM inference", "GGUF quantization", "llama.cpp runner", "commandrun"]
timestamp: 2026-11-27T20:43:43.734155+00:00
source: agentmemory
session_id: local-00da04fdda006df4dea98b1fcd9377b6ecace1da8419003a62c239550be2e3f5
importance: 2
confidence: 1
---
# Summary

A terminal command queried the local Ollama server to list loaded models. The response showed a single 14.8B DeepSeek-R1 distilled Qwen model loaded in llama.cpp, confirming the local inference setup and available model capacity.

## Facts
- Ollama API responded on localhost:11434 with exit code 0
- One model is currently loaded: DeepSeek-R1-Distill-Qwen-14B-Uncensored.i1-IQ1_M-1738611042937:latest
- Model details: 14.8B parameters, GGUF format, qwen2 family, runner llamacpp
- Model size is 9847848304 bytes (~9.85 GB) and matches size_vram
- Context length is 32768 tokens; digest ef926b2928dbaaf8d7fa22f956e7f76201b1b040e663bc78536b43665257eb88
- expires_at is 2026-11-27T14:43:33.565358-06:00

## Concepts
- Ollama API /api/ps
- local LLM inference
- GGUF quantization
- llama.cpp runner

_Importance: 2 · Confidence: 1_
