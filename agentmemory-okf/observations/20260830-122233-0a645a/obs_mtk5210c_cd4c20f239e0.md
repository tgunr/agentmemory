---
type: CommandRun
title: Direct llama server check via SSH failed
description: SSH to pve.local, curl to local llama API at port 8080
resource: agentmemory://observation/obs_mtk5210c_cd4c20f239e0
tags: ["llama.cpp inference server", "GGUF model", "HTTP API health check", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-02T13:35:14.073847+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local attempted to query a locally running llama inference server on port 8080 with a Qwen2.5-7B GGUF model. The curl request returned http=000, indicating the connection was refused or the server was not listening, so the response file was never written and the subsequent Python parse failed with FileNotFoundError. This confirms the llama server is currently unreachable on the target host.

## Facts
- SSH target: pve.local
- Target endpoint: http://127.0.0.1:8080/v1/chat/completions
- Model path: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- HTTP response code: 000 (connection failed)
- Output file /tmp/direct.out was not created, causing FileNotFoundError
- Exit code was 0 despite the service check failure

## Concepts
- llama.cpp inference server
- GGUF model
- HTTP API health check
- SSH remote command execution

## Files
- `/tmp/direct.out`

_Importance: 4 · Confidence: 1_
