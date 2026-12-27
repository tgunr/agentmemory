---
type: CommandRun
title: Started llama.cpp server on pve.local
description: Background SSH process hosting Qwen2.5-14B model on port 8080
resource: agentmemory://observation/obs_mtg5w0kh_a91f5eb32607
tags: ["llama.cpp server", "LLM inference", "GGUF model", "Qwen2.5-14B", "background process", "commandrun"]
timestamp: 2026-08-30T18:47:28.474638+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Launched a background llama.cpp inference server on pve.local serving the Qwen2.5-14B GGUF model via CPU. The process is monitored for startup completion or errors, indicating preparation for LLM API usage.

## Facts
- Ran llama_cpp.server via SSH on pve.local with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server configured with n_gpu_layers 0 (CPU only), n_ctx 131072, n_threads 48, n_batch 1024, host 127.0.0.1, port 8080
- Process started with PID 94967, session ID proc_e936cdb7ef01, exit code 0
- Watch patterns set for Uvicorn running, Application startup complete, error, Error

## Concepts
- llama.cpp server
- LLM inference
- GGUF model
- Qwen2.5-14B
- background process

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
