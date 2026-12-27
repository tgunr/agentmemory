---
type: CommandRun
title: llama.cpp server failed to bind port 8080
description: Process session proc_e936cdb7ef01 exited with code 1
resource: agentmemory://observation/obs_mtg5wqmz_96cb1b8131c2
tags: ["llama.cpp server", "port binding conflict", "LLM inference server", "commandrun"]
timestamp: 2026-08-30T18:48:02.264436+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A llama.cpp inference server was started over SSH on pve.local to serve the Qwen2.5-14B GGUF model on port 8080. The process initialized successfully but exited immediately with code 1 because port 8080 was already bound by another process, preventing the server from accepting connections.

## Facts
- SSH command to pve.local launched python -m llama_cpp.server serving qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- Server listened on 127.0.0.1:8080 with n_gpu_layers 0, n_ctx 131072, n_threads 48, n_batch 1024
- Process exited with code 1 due to [Errno 98] address already in use on 127.0.0.1:8080
- Server startup completed (PID 1935967) before the bind failure

## Concepts
- llama.cpp server
- port binding conflict
- LLM inference server

## Files
- `~/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`
- `~/.hermes/hermes-agent/venv/bin/activate`

_Importance: 4 · Confidence: 1_
