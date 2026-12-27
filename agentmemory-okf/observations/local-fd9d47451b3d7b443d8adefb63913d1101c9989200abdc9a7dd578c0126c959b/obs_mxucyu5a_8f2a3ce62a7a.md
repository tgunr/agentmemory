---
type: CommandRun
title: Checked agentmemory health metrics and Ollama process
description: Monitoring command after 60-second delay
resource: agentmemory://observation/obs_mxucyu5a_8f2a3ce62a7a
tags: ["agentmemory health metrics", "LLM compression latency", "Ollama process monitoring", "commandrun"]
timestamp: 2026-12-19T11:53:13.246095+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The health endpoint returned high failure counts and latency for both compression and summarization functions. Ollama was running qwen3:8b at full CPU utilization, while the expected agentmemory log file was unavailable.

## Facts
- mem::compress: 44357 successes, 68342 failures, 16750 ms average latency
- mem::summarize: 10046 successes, 45142 failures, 4419 ms average latency
- Ollama process qwen3:8b (500a1f067a9f) is 7.0 GB and using 100% CPU
- Expected agentmemory log path did not exist
- Command exited successfully with code 0

## Concepts
- agentmemory health metrics
- LLM compression latency
- Ollama process monitoring

_Importance: 5 · Confidence: 1_
