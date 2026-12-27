---
type: CommandRun
title: AgentMemory health check and ollama process monitoring
description: Terminal command measured mem::compress and mem::summarize metrics over 120 seconds
resource: agentmemory://observation/obs_mxue8gpa_7506c75a2efe
tags: ["agentmemory health check", "function metrics monitoring", "ollama process management", "HTTP bearer authentication", "commandrun"]
timestamp: 2026-12-19T12:28:41.998870+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command authenticated against the AgentMemory service at localhost:3111 using a secret from /home/davec/.agentmemory/.env, polled the health endpoint at t=0 and t=120 seconds, and listed running Ollama models. The metrics show mem::compress accumulating additional failures while mem::summarize remained static, and both Ollama models are running at 100% CPU.

## Facts
- Status ok, exit code 0, duration 165630ms (~165.6s)
- livez endpoint returned HTTP 200
- At t=0: mem::compress 44357 success / 68542 failure; mem::summarize 10046 success / 45142 failure
- At t=120: mem::compress 44357 success / 68555 failure with avg latency 16774ms; mem::summarize 10046 success / 45142 failure with avg latency 4419ms
- mem::compress failure count increased by 13 over 120 seconds; mem::summarize unchanged
- Ollama running qwen3:1.7b (2.5 GB, 100% CPU, ~4 min remaining) and qwen3:8b (7.0 GB, 100% CPU, ~1 min remaining)
- Auth secret read from /home/davec/.agentmemory/.env
- Command auto-approved via saved 'always' approval after -c flag warning

## Concepts
- agentmemory health check
- function metrics monitoring
- ollama process management
- HTTP bearer authentication

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
