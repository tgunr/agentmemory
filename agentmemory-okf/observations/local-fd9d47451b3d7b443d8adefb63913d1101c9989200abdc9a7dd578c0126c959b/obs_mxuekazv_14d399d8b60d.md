---
type: CommandRun
title: Stop Ollama qwen3:1.7b model under high system load
description: Terminal command to stop model and check system status
resource: agentmemory://observation/obs_mxuekazv_14d399d8b60d
tags: ["Ollama model management", "LLM inference CPU load", "system load monitoring", "commandrun"]
timestamp: 2026-12-19T12:37:54.475614+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Stopped the qwen3:1.7b Ollama model which was consuming 100% CPU, then verified system status via ollama ps and uptime. The machine is under severe sustained CPU load with load averages around 33-40 across 1, 5, and 15 minute windows, indicating heavy pressure likely from model inference workloads.

## Facts
- Executed command: ollama stop qwen3:1.7b 2>/dev/null; sleep 3; ollama ps; uptime
- Model qwen3:1.7b (ID: 8f68893c685c, 2.5 GB) was in Stopping... state at 100% CPU
- System uptime: 5 days, 13:34 with 12 users logged in
- Load averages: 32.65 (1 min), 35.50 (5 min), 39.59 (15 min)
- Command completed successfully with exit code 0 after 3358ms

## Concepts
- Ollama model management
- LLM inference CPU load
- system load monitoring

_Importance: 5 · Confidence: 1_
