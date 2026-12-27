---
type: CommandRun
title: SSH status check of llama proxy and server on pve.local
description: Remote process and port inspection via ssh pve.local
resource: agentmemory://observation/obs_mtk4mlc8_7bab6b628810
tags: ["llama.cpp server", "SSH process inspection", "port 9090 listener", "commandrun"]
timestamp: 2026-09-02T13:23:13.925393+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A remote status check over SSH on pve.local inspected llama-related processes and listeners. Port 9090 is listening and a llama_cpp.server is active on port 8080 serving a Qwen2.5-7B GGUF model with a 131k context window, but no dedicated llama_proxy process was found running.

## Facts
- No llama_proxy process is running; pgrep matched only the invoking zsh shell
- Port 9090 is in LISTEN state on *:9090
- llama_cpp.server PID 2344864 running on pve.local listening on 127.0.0.1:8080
- Model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Server args: n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024
- SSH command exit code 0

## Concepts
- llama.cpp server
- SSH process inspection
- port 9090 listener

_Importance: 4 · Confidence: 1_
