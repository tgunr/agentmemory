---
type: CommandRun
title: Launched llama-cpp server on pve.local
description: Background SSH process serving Qwen2.5-7B GGUF model on port 8080
resource: agentmemory://observation/obs_mtk4l23j_f13ad93bda2d
tags: ["llama.cpp server", "GGUF model quantization", "CPU inference", "contexto largo / large context window", "commandrun"]
timestamp: 2026-09-02T13:22:02.330166+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background process was started on pve.local to host a llama.cpp inference server for the Qwen2.5-7B-instruct GGUF model. The server runs CPU-only with a 128K context window and is configured to listen on localhost port 8080. The system will monitor output for startup confirmation or error signals.

## Facts
- Command executed via SSH on pve.local in background mode
- Python environment activated from ~/.hermes/hermes-agent/venv/bin/activate
- Model: ~/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf (Q4_K_M quantized, split file 1 of 2)
- Server config: n_gpu_layers=0 (CPU only), n_ctx=131072, n_threads=48, n_batch=1024
- Bound to host 127.0.0.1 port 8080
- Process started: PID 93104, session proc_0646490361ff, exit_code 0
- Watch patterns: Uvicorn running, Application startup complete, error, Error

## Concepts
- llama.cpp server
- GGUF model quantization
- CPU inference
- contexto largo / large context window

## Files
- `~/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
