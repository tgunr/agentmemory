---
type: CommandRun
title: Poll running llama.cpp inference server via SSH
description: process poll for session proc_e8f6535f8ea3
resource: agentmemory://observation/obs_mtg6gdci_46df087b2a2e
tags: ["llama.cpp server", "LLM inference", "uvicorn", "chat completions API", "CPU offloading", "commandrun"]
timestamp: 2026-08-30T19:03:18.160609+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The agent polled a long-running llama.cpp server process launched over SSH on pve.local. The server is CPU-only (0 GPU layers), bound to localhost:8080, and has successfully served a chat/completions request, indicating the local LLM inference endpoint is operational.

## Facts
- Polled process session proc_e8f6535f8ea3; status is running
- Command runs on pve.local via ssh, activating ~/.hermes/hermes-agent/venv and executing python -m llama_cpp.server
- Model: ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server flags: --n_gpu_layers 0 --n_ctx 131072 --n_threads 48 --n_batch 1024 --host 127.0.0.1 --port 8080
- PID 2108, uptime 669 seconds; uvicorn running on http://127.0.0.1:8080
- Output preview shows /v1/chat/completions returning 200 OK; several 404s for other endpoints

## Concepts
- llama.cpp server
- LLM inference
- uvicorn
- chat completions API
- CPU offloading

## Files
- `/home/*/.hermes/hermes-agent/venv/bin/activate`
- `/home/*/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
