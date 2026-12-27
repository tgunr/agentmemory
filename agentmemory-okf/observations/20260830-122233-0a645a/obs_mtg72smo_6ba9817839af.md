---
type: CommandRun
title: llama_cpp.server restart via SSH exited with code 255
description: Session proc_144e7346188d on host pve.local
resource: agentmemory://observation/obs_mtg72smo_6ba9817839af
tags: ["llama.cpp server", "LLM inference", "GGUF model", "CPU inference", "SSH process management", "commandrun"]
timestamp: 2026-08-30T19:20:44.396345+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A post_tool_call process wait completed for an SSH session to pve.local that attempted to restart the llama_cpp.server with a Qwen2.5-14B quantized GGUF model on CPU. The sequence killed any existing server instance, activated the hermes-agent virtualenv, and launched the server, but it exited immediately with code 255 after printing "User startup complete," indicating the server failed to start or bind successfully.

## Facts
- Command ran over SSH on pve.local: pkill -9 -f "llama_cpp.server", then activated ~/.hermes/hermes-agent/venv and launched python -m llama_cpp.server
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf (split GGUF, Q4_K_M quantized)
- Server flags: --n_gpu_layers 0 (CPU-only), --n_ctx 131072, --n_threads 48, --n_batch 1024, --host 127.0.0.1 --port 8080
- Process exited with code 255; only output was "User startup complete"

## Concepts
- llama.cpp server
- LLM inference
- GGUF model
- CPU inference
- SSH process management

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
