---
type: CommandRun
title: llama.cpp server started via SSH on pve.local
description: Qwen2.5-14B GGUF model serving on port 8080, CPU-only
resource: agentmemory://observation/obs_mtg604ez_63748dc4c57d
tags: ["llama.cpp server", "LLM inference", "GGUF model", "CPU inference", "commandrun"]
timestamp: 2026-08-30T18:50:40.089064+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote process was launched over SSH to serve a Qwen2.5-14B GGUF model using llama.cpp's Python server on pve.local. The server started successfully and is listening on localhost port 8080, but the 120s wait window elapsed before the command returned, so the process is still running in the background and should be polled or monitored separately.

## Facts
- SSH command executed on pve.local to start llama_cpp.server via Python venv at ~/.hermes/hermes-agent/venv
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Inference settings: n_gpu_layers 0 (CPU), n_ctx 131072, n_threads 48, n_batch 1024
- Server bound to 127.0.0.1:8080, Uvicorn running, PID 1938758
- Wait timed out after 120s but process remained running with 134s uptime

## Concepts
- llama.cpp server
- LLM inference
- GGUF model
- CPU inference

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
