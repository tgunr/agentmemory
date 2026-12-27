---
type: CommandRun
title: llama.cpp cleanup and health check failed on pve.local
description: SSH to pve.local removed stale dir; LLM server health check returned http=000
resource: agentmemory://observation/obs_mtg71rzt_adf914ab9424
tags: ["llama.cpp", "LLM inference server", "HTTP health check", "SSH remote execution", "commandrun"]
timestamp: 2026-08-30T19:19:56.916357+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

Cleaned a stale llama.cpp pointer directory on pve.local, then attempted a direct HTTP health check against a local LLM inference server on port 8080. The connection failed (http=000), no response file was written, and the subsequent JSON parse threw FileNotFoundError, indicating the server is not running or not accepting connections.

## Facts
- SSH target: pve.local
- Executed: rm -rf ~/llama.cpp (auto-approved despite recursive delete flag)
- Health check: POST to http://127.0.0.1:8080/v1/chat/completions with model /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf
- curl result: http=000, /tmp/h.out not created
- Python parse failed: FileNotFoundError for /tmp/h.out
- Shell exit code: 0 despite health check failure

## Concepts
- llama.cpp
- LLM inference server
- HTTP health check
- SSH remote execution

## Files
- `~/llama.cpp`
- `/tmp/h.json`
- `/tmp/h.out`
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 5 · Confidence: 1_
