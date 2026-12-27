---
type: CommandRun
title: llama.cpp server started remotely on port 8080
description: Wait on SSH-launched llama_cpp server process returned timeout while still running.
resource: agentmemory://observation/obs_mtg5n0kt_64e3ede1addc
tags: ["llama_cpp.server", "llama.cpp inference server", "SSH remote process", "GPU offload disabled", "Uvicorn", "large language model inference", "commandrun"]
timestamp: 2026-08-30T18:40:28.586141+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A wait on an SSH-launched llama_cpp server process expired after 120 seconds, but the process is still running and uvicorn reports startup complete on 127.0.0.1:8080. This means the inference server is available, and future waits should use background execution with completion notification.

## Facts
- Process wait session proc_a547eb9f0991 timed out after a 120s window, but process_running was true and uptime was 134s; this is not an error.
- Command was run via ssh pve.local with cd ~, source ~/.hermes/hermes-agent/venv/bin/activate, and exec python -m llama_cpp.server.
- Model was ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf with --n_gpu_layers 0 --n_ctx 131072 --n_threads 48 --n_batch 1024 --host 127.0.0.1 --port 8080.
- Uvicorn reported startup complete and was running on http://127.0.0.1:8080 with no error output.
- Next time, poll later or use terminal background execution with notify_on_complete=true for automatic notification.

## Concepts
- llama_cpp.server
- llama.cpp inference server
- SSH remote process
- GPU offload disabled
- Uvicorn
- large language model inference

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 4 · Confidence: 1_
