---
type: CommandRun
title: Started llama_cpp server via SSH on pve.local
description: Background process launched successfully
resource: agentmemory://observation/obs_mtg5ho2n_dd63c8aad2e2
tags: ["llama.cpp server", "local LLM inference", "Qwen 2.5", "commandrun"]
timestamp: 2026-08-30T18:36:19.098748+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A llama.cpp server was started in the background over SSH on pve.local using the Qwen 2.5 14B instruct model. It listens on localhost:8080 with 131072 context length and 48 threads. The process launched successfully with PID 80332.

## Facts
- SSH target: pve.local
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Parameters: n_gpu_layers=0, n_ctx=131072, n_threads=48, n_batch=1024
- Bind address: 127.0.0.1:8080
- Session ID: proc_836767829871, PID: 80332
- Exit code: 0, process running in background

## Concepts
- llama.cpp server
- local LLM inference
- Qwen 2.5

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
