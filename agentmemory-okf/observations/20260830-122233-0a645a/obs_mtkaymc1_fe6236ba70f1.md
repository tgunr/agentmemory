---
type: CommandRun
title: llama.cpp server status check on pve.local
description: SSH command verified llama server process, port 8080 listener, and proxy log
resource: agentmemory://observation/obs_mtkaymc1_fe6236ba70f1
tags: ["llama.cpp server", "LLM inference proxy", "uvicorn", "ポート 8080", "commandrun"]
timestamp: 2026-09-02T16:20:32.782332+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Ran an SSH command on pve.local to verify the llama.cpp server status. Confirmed a python llama_cpp.server process is active listening on 127.0.0.1:8080 serving a Qwen2.5-7B GGUF model with a 131k context window. The proxy log indicates uvicorn is running on port 9091, suggesting a proxy layer sits in front of the llama server.

## Facts
- Process PID 2417903 running python -m llama_cpp.server on pve.local
- Model path: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Server args: --n_gpu_layers 0 --n_ctx 131072 --n_threads 48 --n_batch 1024 --host 127.0.0.1 --port 8080
- Port 8080 LISTEN on 127.0.0.1:8080 owned by python PID 2417903
- /tmp/llama_proxy.log shows uvicorn running on http://127.0.0.1:9091
- Command exit code: 0

## Concepts
- llama.cpp server
- LLM inference proxy
- uvicorn
- ポート 8080

## Files
- `/tmp/llama_proxy.log`

_Importance: 4 · Confidence: 1_
