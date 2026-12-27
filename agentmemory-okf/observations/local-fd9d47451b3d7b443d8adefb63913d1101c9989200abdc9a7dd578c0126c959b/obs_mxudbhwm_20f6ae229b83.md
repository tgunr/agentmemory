---
type: CommandRun
title: Monitored agentmemory health and Ollama process
description: 90-second comparison of function metrics after service livez check
resource: agentmemory://observation/obs_mxudbhwm_20f6ae229b83
tags: ["agentmemory health metrics", "Ollama qwen3:8b", "service monitoring", "commandrun"]
timestamp: 2026-12-19T12:03:03.910375+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The command confirmed the agentmemory service was live and captured health metrics over a 90-second interval. Compression failures increased slightly while summarize metrics stayed flat, and Ollama was running qwen3:8b on CPU.

## Facts
- agentmemory livez returned HTTP 200
- At t0, mem::compress had 44357 successes and 68407 failures
- At t0, mem::summarize had 10046 successes and 45142 failures
- At t90, mem::compress had 44357 successes and 68411 failures, an increase of 4 failures
- At t90, mem::summarize remained at 10046 successes and 45142 failures
- ollama ps showed qwen3:8b (7.0 GB) running at 100% CPU with about 2 minutes remaining

## Concepts
- agentmemory health metrics
- Ollama qwen3:8b
- service monitoring

_Importance: 5 · Confidence: 1_
