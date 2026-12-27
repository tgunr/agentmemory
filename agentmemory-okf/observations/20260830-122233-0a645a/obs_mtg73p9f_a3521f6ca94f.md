---
type: CommandRun
title: Started llama.cpp server on pve.local via SSH
description: Background process serving Qwen2.5-14B GGUF model on port 8080
resource: agentmemory://observation/obs_mtg73p9f_a3521f6ca94f
tags: ["llama.cpp server", "LLM inference", "Qwen2.5-14B", "GGUF model", "CPU inference", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:21:26.687631+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background SSH command launched a llama.cpp HTTP server on pve.local, serving the Qwen2.5-14B 4-bit quantized GGUF model. The server runs CPU-only on localhost:8080 with a large 131072-token context, and startup completion or errors are being monitored for notification.

## Facts
- Command executed via SSH on pve.local in background mode
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Python virtual env: ~/.hermes/hermes-agent/venv/bin/activate
- llama.cpp server args: --n_gpu_layers 0 --n_ctx 131072 --n_threads 48 --n_batch 1024 --host 127.0.0.1 --port 8080
- CPU-only inference (0 GPU layers), 131072 token context window
- Process started: PID 64472, session_id proc_16292432fc1e, exit_code 0
- Watch patterns: Uvicorn running, Application startup complete, error, Error

## Concepts
- llama.cpp server
- LLM inference
- Qwen2.5-14B
- GGUF model
- CPU inference
- SSH remote execution

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
