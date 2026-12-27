---
type: CommandRun
title: Started llama.cpp server in background via SSH
description: SSH to pve.local, activated venv, launched llama_cpp.server on port 8080
resource: agentmemory://observation/obs_mtg6rvux_f86e0eff53ea
tags: ["llama.cpp inference server", "Qwen2.5 LLM", "background process", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:12:15.367182+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background terminal command started an LLM inference server on a remote machine via SSH. The server runs llama_cpp.server serving the Qwen2.5-14B GGUF model entirely on CPU with a large 131k context window, listening locally on port 8080. The process was launched detached so the agent can monitor startup via log patterns.

## Facts
- Command ran over SSH to host pve.local
- Activated Python venv at ~/.hermes/hermes-agent/venv/bin/activate
- Executed python -m llama_cpp.server with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server flags: --n_gpu_layers 0 (CPU only), --n_ctx 131072, --n_threads 48, --n_batch 1024, --host 127.0.0.1, --port 8080
- Process started in background with PID 68336 and session_id proc_629af7b26777
- Notification watch patterns: "Uvicorn running", "Application startup complete", "error", "Error"

## Concepts
- llama.cpp inference server
- Qwen2.5 LLM
- background process
- SSH remote execution

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
