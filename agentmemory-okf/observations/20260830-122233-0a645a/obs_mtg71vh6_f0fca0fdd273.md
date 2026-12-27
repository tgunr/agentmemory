---
type: CommandRun
title: Llama.cpp server logs retrieved for Qwen2.5-14B on pve.local
description: Session proc_629af7b26777, 8 of 610 log lines shown
resource: agentmemory://observation/obs_mtg71vh6_f0fca0fdd273
tags: ["llama.cpp server", "LLM inference", "Qwen2.5-14B", "CPU-only inference", "remote execution via ssh", "commandrun"]
timestamp: 2026-08-30T19:20:01.431316+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Retrieved recent logs from a running llama.cpp inference server hosted remotely on pve.local via SSH. The server is running Qwen2.5-14B in CPU-only mode with a 128k context window and is successfully handling chat completions, though several legacy API endpoints return 404.

## Facts
- Command executed via ssh on pve.local to start llama_cpp.server with Qwen2.5-14B-instruct-q4_k_m GGUF model
- Server configured CPU-only (--n_gpu_layers 0), 128k context, 48 threads, batch 1024, listening on 127.0.0.1:8080
- POST /v1/chat/completions returned 200 OK twice; several GET endpoints (/api/v1/models, /api/tags, /v1/props, /props, /version) returned 404 Not Found
- Process status: running; total log lines 610, displaying 8 lines
- Session ID: proc_629af7b26777

## Concepts
- llama.cpp server
- LLM inference
- Qwen2.5-14B
- CPU-only inference
- remote execution via ssh

_Importance: 4 · Confidence: 1_
