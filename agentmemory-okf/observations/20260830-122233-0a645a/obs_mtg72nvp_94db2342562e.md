---
type: CommandRun
title: Restarted llama.cpp inference server on pve.local
description: Background SSH command to launch Qwen2.5-14B CPU server
resource: agentmemory://observation/obs_mtg72nvp_94db2342562e
tags: ["llama.cpp server", "LLM inference", "Qwen2.5", "GGUF model", "CPU inference", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:20:38.240972+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background SSH command was run on pve.local to restart the llama.cpp inference server. It killed any prior llama_cpp.server instances, activated the agent virtualenv, and launched the Qwen2.5-14B Q4_K_M GGUF model (part 1 of 3) on CPU with a 131072-token context bound to 127.0.0.1:8080. The server process began successfully as PID 48321 under session proc_144e7346188d with startup and error log patterns being monitored.

## Facts
- Executed via SSH on pve.local in background mode
- Force-killed existing llama_cpp.server processes with pkill -9 before restart
- Activated venv at ~/.hermes/hermes-agent/venv/bin/activate
- Started python -m llama_cpp.server with model ~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server params: n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024, host 127.0.0.1, port 8080
- Process started as PID 48321, session proc_144e7346188d, exit_code 0
- Command auto-approved despite force-kill flag; watching logs for Uvicorn running, Application startup complete, error, Error

## Concepts
- llama.cpp server
- LLM inference
- Qwen2.5
- GGUF model
- CPU inference
- SSH remote execution

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 5 · Confidence: 1_
