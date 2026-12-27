---
type: CommandRun
title: Started llama.cpp server on pve.local via SSH
description: Background process launched with Qwen 2.5 14B GGUF
resource: agentmemory://observation/obs_mtg591m0_d4ffd7cd7c5b
tags: ["llama.cpp server", "SSH background process", "Qwen 2.5 14B GGUF", "commandrun"]
timestamp: 2026-08-30T18:29:36.739588+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A background SSH command started a local llama.cpp server on pve.local using the Qwen 2.5 14B instruct GGUF model. The process launched successfully with PID 52015 and is configured for CPU-only inference with 48 threads and an 8192-token context window.

## Facts
- Command ran over SSH to pve.local as a background process
- Activated venv at ~/.hermes/hermes-agent/venv/bin/activate
- Server: python -m llama_cpp.server
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Options: n_gpu_layers=0, n_ctx=8192, n_threads=48, host=127.0.0.1, port=8080
- Background session ID: proc_59641cdf84e8
- PID: 52015
- Exit code: 0
- Watch patterns: "Uvicorn running", "Application startup complete", "error", "Error"

## Concepts
- llama.cpp server
- SSH background process
- Qwen 2.5 14B GGUF

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 4 · Confidence: 1_
