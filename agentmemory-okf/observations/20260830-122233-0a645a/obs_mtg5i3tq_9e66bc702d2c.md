---
type: Error
title: llama_cpp server failed to bind port 8080
description: Remote SSH process exited with code 1 due to address already in use
resource: agentmemory://observation/obs_mtg5i3tq_9e66bc702d2c
tags: ["llama.cpp", "port conflict", "remote process", "error"]
timestamp: 2026-08-30T18:36:39.515471+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

The remote llama.cpp server process started successfully but could not bind to its configured localhost port. The failure indicates another process is already listening on 127.0.0.1:8080, so the server shut down.

## Facts
- SSH session proc_836767829871 exited with code 1
- The command launched python -m llama_cpp.server with the Qwen 2.5 14B Q4_K_M model
- Application startup completed before the bind attempt failed
- Bind on 127.0.0.1:8080 failed with Errno 98 because the address was already in use

## Concepts
- llama.cpp
- port conflict
- remote process

_Importance: 5 · Confidence: 1_
