---
type: CommandRun
title: llama_cpp server startup wait timed out, server still running
description: Wait on process proc_f68874172ad3 for an SSH-launched llama_cpp server
resource: agentmemory://observation/obs_mtg5cbwn_a2ba18d24fa6
tags: ["llama_cpp.server", "Qwen 2.5", "GGUF quantized model", "Uvicorn", "SSH remote process launch", "local inference server", "commandrun"]
timestamp: 2026-08-30T18:32:10.052110+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The 120-second wait for the llama_cpp server process timed out, but the server had already started successfully and remained running on 127.0.0.1:8080. This is a background server that needs ongoing polling or background-mode notification rather than foreground waiting.

## Facts
- Wait on session proc_f68874172ad3 timed out after 120s, but process_running is true with uptime 134s, so it is not an error.
- Command SSHes to pve.local, activates ~/.hermes/hermes-agent/venv, and runs python -m llama_cpp.server with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf.
- Server options: --n_gpu_layers 0, --n_ctx 8192, --n_threads 48, --host 127.0.0.1, --port 8080.
- Logs show chat tokens (eos: <|im_end|>, bos: <|endoftext|>), application startup complete, and Uvicorn running on http://127.0.0.1:8080.
- Recommended next action: poll again later or use terminal background=true with notify_on_complete=true for automatic notification.

## Concepts
- llama_cpp.server
- Qwen 2.5
- GGUF quantized model
- Uvicorn
- SSH remote process launch
- local inference server

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv`

_Importance: 5 · Confidence: 1_
