---
type: CommandRun
title: Benchmark qwen3 models via Ollama (1.7b timed out)
description: Iterating qwen3:1.7b then qwen3:0.6b against localhost:11434 chat completions
resource: agentmemory://observation/obs_mxudtygx_4c793c82077a
tags: ["Ollama", "local LLM inference", "model benchmarking", "qwen3", "commandrun"]
timestamp: 2026-12-19T12:17:25.185303+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A long-running benchmark of local Ollama models was executed. The larger qwen3:1.7b model failed to respond within 300s (curl exit 28), while qwen3:0.6b remained running when the wait window closed. The process is still active and will notify on exit.

## Facts
- Shell loop tests qwen3:1.7b then qwen3:0.6b via /usr/bin/time curl to http://localhost:11434/v1/chat/completions
- qwen3:1.7b curl exited status 28 (timeout) after 300.02s; no /tmp/am_resp_qwen3:1.7b.json created
- qwen3:0.6b request still in progress when the 180s wait window elapsed
- Process still running at 428s uptime; wait was clamped from 300s to 180s
- Request payload sourced from /tmp/am_req.json with per-model copies /tmp/am_req_$m.json

## Concepts
- Ollama
- local LLM inference
- model benchmarking
- qwen3

## Files
- `/tmp/am_req.json`

_Importance: 5 · Confidence: 1_
