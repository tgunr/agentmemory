---
type: CommandRun
title: llama.cpp server started via SSH on pve.local
description: session_id proc_e8f6535f8ea3
resource: agentmemory://observation/obs_mtg6j8zu_ea5b06958426
tags: ["llama.cpp server", "LLM inference", "GGUF model", "OpenAI-compatible API", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:05:32.487837+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A Qwen2.5-14B instruct GGUF model was served through llama.cpp's OpenAI-compatible server via SSH on pve.local. The server runs CPU-only with a 131k context window on localhost port 8080 and is actively responding to chat completion requests.

## Facts
- Executed over SSH on pve.local using venv at ~/.hermes/hermes-agent/venv
- Runs python -m llama_cpp.server with model qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- CPU-only inference: n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024
- Bound to 127.0.0.1:8080, Uvicorn process PID 1947632
- Server status: running; handled POST /v1/chat/completions with 200 OK after initial 404 probes

## Concepts
- llama.cpp server
- LLM inference
- GGUF model
- OpenAI-compatible API
- SSH remote execution

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
