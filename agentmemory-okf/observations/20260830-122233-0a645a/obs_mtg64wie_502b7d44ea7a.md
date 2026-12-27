---
type: CommandRun
title: llama.cpp server started on pve.local via SSH
description: Process wait session proc_e8f6535f8ea3 timed out after 120s while server still running
resource: agentmemory://observation/obs_mtg64wie_502b7d44ea7a
tags: ["llama.cpp server", "LLM inference", "SSH remote execution", "GGUF model", "Uvicorn", "commandrun"]
timestamp: 2026-08-30T18:54:23.120216+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background process was started via SSH on pve.local to host a llama.cpp inference server for the Qwen2.5-14B model. The 120-second wait window elapsed while the server was still running, confirming successful startup on port 8080 but requiring further polling or background notification to monitor the process.

## Facts
- SSH command executed on pve.local to start python -m llama_cpp.server with Qwen2.5-14B GGUF model
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf, args: --n_gpu_layers 0 --n_ctx 131072 --n_threads 48 --n_batch 1024 --host 127.0.0.1 --port 8080
- Server started successfully: Uvicorn running on http://127.0.0.1:8080, PID 1947632, uptime 134s
- Wait status: timeout after 120s, process still running, session proc_e8f6535f8ea3
- Virtual environment activated: ~/.hermes/hermes-agent/venv/bin/activate

## Concepts
- llama.cpp server
- LLM inference
- SSH remote execution
- GGUF model
- Uvicorn

## Files
- `~/.hermes/hermes-agent/venv/bin/activate`
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
