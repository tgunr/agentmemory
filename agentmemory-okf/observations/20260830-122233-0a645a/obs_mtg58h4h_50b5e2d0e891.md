---
type: CommandRun
title: Start llama_cpp server on pve.local via SSH
description: Background process launched to serve Qwen 2.5 14B model
resource: agentmemory://observation/obs_mtg58h4h_50b5e2d0e891
tags: ["llama_cpp server", "SSH remote execution", "GGUF model serving", "background process monitoring", "commandrun"]
timestamp: 2026-08-30T18:29:10.188405+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH background process was launched on pve.local to start a llama_cpp inference server serving the Qwen 2.5 14B instruct GGUF model. The server is configured for CPU-only inference with 48 threads, 8192 context length, bound to localhost port 8080. The process started successfully and is being monitored for readiness and errors.

## Facts
- Command executed over SSH to pve.local
- Activated Python venv at ~/.hermes/hermes-agent/venv/bin/activate
- Launched python -m llama_cpp.server with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server config: n_gpu_layers=0, n_ctx=8192, n_threads=48, host=127.0.0.1, port=8080, verbose
- Process started in background with session_id=proc_1d05df4e8caf, pid=47568, exit_code=0
- Watch patterns configured: llama, error, ready, server

## Concepts
- llama_cpp server
- SSH remote execution
- GGUF model serving
- background process monitoring

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 4 · Confidence: 1_
