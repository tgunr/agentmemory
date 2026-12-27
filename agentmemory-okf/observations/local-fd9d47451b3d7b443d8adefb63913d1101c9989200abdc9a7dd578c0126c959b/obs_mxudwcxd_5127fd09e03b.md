---
type: CommandRun
title: System load check reveals extreme CPU usage from ollama
description: uptime, top processes, ollama ps, nproc, loadavg
resource: agentmemory://observation/obs_mxudwcxd_5127fd09e03b
tags: ["system monitoring", "ollama LLM inference", "high CPU load", "サーバーリソース監視", "commandrun"]
timestamp: 2026-12-19T12:19:17.233646+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Ran a system diagnostic command to check CPU and memory pressure. Output shows load averages near 67-68 on a 56-core machine, with three ollama processes consuming over 1500% CPU each and three quantized Qwen3 models resident in GPU/CPU memory at full utilization. This indicates the system is heavily saturated by LLM inference workloads.

## Facts
- System uptime: 5 days, 13:15 with 12 users
- Load averages: 67.18 (1m), 68.74 (5m), 49.01 (15m)
- CPU cores: 56
- ollama PID 3211525 at 2418% CPU, 3.2% MEM, elapsed 29:17
- ollama PID 3333201 at 1805% CPU; ollama PID 3361406 at 1553% CPU
- Loaded models: qwen3:1.7b (2.5 GB), qwen3:0.6b (1.7 GB), qwen3:8b (7.0 GB), all at 100% CPU
- Load is extremely high relative to 56 cores, indicating severe saturation

## Concepts
- system monitoring
- ollama LLM inference
- high CPU load
- サーバーリソース監視

## Files
- `/proc/loadavg`

_Importance: 5 · Confidence: 1_
