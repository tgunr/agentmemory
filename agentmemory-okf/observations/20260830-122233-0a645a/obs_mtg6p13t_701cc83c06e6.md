---
type: CommandRun
title: llama.cpp server started on remote host via SSH
description: Qwen2.5-14B model server running on pve.local:8080
resource: agentmemory://observation/obs_mtg6p13t_701cc83c06e6
tags: ["llama.cpp server", "LLM inference", "SSH remote execution", "Qwen2.5-14B", "chat completions API", "commandrun"]
timestamp: 2026-08-30T19:10:02.196257+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A llama.cpp inference server was launched via SSH on pve.local using the Qwen2.5-14B GGUF model. The observation window timed out after 120 seconds, but the process remains active and is successfully serving chat completion requests on port 8080.

## Facts
- SSH command executed on pve.local to launch llama.cpp server in a Python venv at ~/.hermes/hermes-agent/venv
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf with n_ctx 131072, n_threads 48, n_batch 1024, n_gpu_layers 0
- Server bound to 127.0.0.1:8080; Uvicorn reported startup complete
- 120-second wait timed out; process still running with uptime 1073s (session proc_e8f6535f8ea3)
- POST /v1/chat/completions returned 200 OK; several probe endpoints returned 404

## Concepts
- llama.cpp server
- LLM inference
- SSH remote execution
- Qwen2.5-14B
- chat completions API

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
