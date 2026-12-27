---
type: CommandRun
title: llama_cpp server restart on pve.local exited with code 255
description: post_tool_call hook on process wait for session proc_f5b45f5faeb2
resource: agentmemory://observation/obs_mthfwhzq_54c41c244108
tags: ["llama.cpp server", "LLM inference", "GGUF model", "SSH remote execution", "Python virtual environment", "commandrun"]
timestamp: 2026-08-31T16:15:33.395618+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The process hook waited for session proc_f5b45f5faeb2 and observed an SSH command to pve.local that killed any existing llama_cpp.server and attempted to launch the Qwen2.5-14B GGUF model via llama_cpp.server on CPU. Despite printing "User startup complete", the command exited with code 255, indicating the server likely failed to start or crashed immediately.

## Facts
- SSH command executed on pve.local to kill and restart llama_cpp.server
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server config: n_gpu_layers 0 (CPU), n_ctx 131072, n_threads 48, n_batch 1024, host 127.0.0.1, port 8080
- Python venv: ~/.hermes/hermes-agent/venv/bin/activate
- Process exited with code 255; output was "User startup complete"
- Session ID: proc_f5b45f5faeb2, wait timeout 120s

## Concepts
- llama.cpp server
- LLM inference
- GGUF model
- SSH remote execution
- Python virtual environment

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
