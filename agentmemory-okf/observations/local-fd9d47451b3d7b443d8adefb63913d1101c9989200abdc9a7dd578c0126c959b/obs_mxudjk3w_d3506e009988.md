---
type: CommandRun
title: System and Ollama load check
description: Terminal diagnostic showing qwen3:8b stopping and high host load
resource: agentmemory://observation/obs_mxudjk3w_d3506e009988
tags: ["Ollama", "model unloading", "system load average", "CPU usage monitoring", "commandrun"]
timestamp: 2026-12-19T12:09:20.012371+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

The diagnostic showed an Ollama model process stopping while the host had very high load and heavy CPU use, suggesting an active inference or system workload. This matters for diagnosing latency or resource contention.

## Facts
- Command was ollama ps; uptime; ps -eo pcpu,comm --sort=-pcpu | head -6; exit code 0 after 1102 ms.
- ollama ps listed qwen3:8b with ID 500a1f067a9f, size 7.0 GB, processor 100% CPU, and UNTIL value Stopping....
- Host uptime was 5 days, 13:05 with 12 users and load average 35.08, 35.35, 27.42.
- Top CPU processes were ollama at 2382% CPU, ps at 1000%, python at 107%, hermes at 62.5%, and java at 38.4%.

## Concepts
- Ollama
- model unloading
- system load average
- CPU usage monitoring

_Importance: 4 · Confidence: 1_
