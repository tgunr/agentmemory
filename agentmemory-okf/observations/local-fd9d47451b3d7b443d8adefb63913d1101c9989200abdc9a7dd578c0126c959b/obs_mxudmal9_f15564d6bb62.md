---
type: CommandRun
title: Polled qwen3:1.7b response file; model still processing after 60s
description: Checked /tmp/am_resp_qwen3:1.7b.json and ollama ps after sleep
resource: agentmemory://observation/obs_mxudmal9_f15564d6bb62
tags: ["ollama model serving", "LLM inference polling", "process status monitoring", "commandrun"]
timestamp: 2026-12-19T12:11:27.645087+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

After a 60-second wait, the response file for the qwen3:1.7b model had not yet been written, indicating generation is still in progress. The model remains loaded and consuming 100% CPU with about four minutes left, while a previously loaded qwen3:8b instance is shutting down.

## Facts
- Command slept 60s then cat /tmp/am_resp_qwen3:1.7b.json | head -c 200 produced no visible content
- ollama ps shows qwen3:1.7b (ID 8f68893c685c, 2.5 GB) still at 100% CPU with ~4 minutes remaining
- qwen3:8b (ID 500a1f067a9f, 7.0 GB) shows status "Stopping..."
- Duration of command: 61415 ms; exit code 0; no error

## Concepts
- ollama model serving
- LLM inference polling
- process status monitoring

## Files
- `/tmp/am_resp_qwen3:1.7b.json`

_Importance: 3 · Confidence: 1_
