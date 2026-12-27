---
type: CommandRun
title: llama-cpp.server started on pve.local via SSH
description: Session proc_629af7b26777 running Qwen2.5-14B GGUF model on port 8080
resource: agentmemory://observation/obs_mtg6z0vv_cad0ef0ee7fa
tags: ["llama.cpp", "LLM inference server", "SSH remote execution", "GGUF model quantization", "commandrun"]
timestamp: 2026-08-30T19:17:48.473887+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A llama.cpp Python server was launched via SSH on pve.local to serve the Qwen2.5-14B quantized GGUF model. The server started successfully on port 8080 and handled chat completion requests, while several legacy API endpoints returned 404 Not Found.

## Facts
- SSH command to pve.local activates ~/.hermes/hermes-agent/venv and runs python -m llama_cpp.server
- Model path: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf with n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024
- Uvicorn running on http://127.0.0.1:8080; model load time 4690.36 ms
- Logs show POST /v1/chat/completions returning 200 OK and multiple 404s for /api/v1/models, /api/tags, /v1/props, /props, /version
- Session ID proc_629af7b26777, status running, 610 total log lines with 12 displayed

## Concepts
- llama.cpp
- LLM inference server
- SSH remote execution
- GGUF model quantization

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
