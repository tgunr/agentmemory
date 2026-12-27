---
type: CommandRun
title: AgentMemory health metrics polled before and after 150s interval
description: Terminal command checked ollama models and AgentMemory function metrics at t=0 and t=150s
resource: agentmemory://observation/obs_mxuecjag_9c67117ea012
tags: ["AgentMemory health metrics", "function metrics monitoring", "ollama model management", "AgentMemory funcionamiento y métricas", "commandrun"]
timestamp: 2026-12-19T12:31:51.976619+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A monitoring command polled the AgentMemory health API twice, 150 seconds apart, capturing success/failure counts and average latency for mem::compress and mem::summarize functions. Between polls, failure counts increased slightly (compress +39, summarize +1) while success counts stayed flat, and latency measurements appeared only in the second poll. The command also managed ollama models, stopping qwen3:8b while qwen3:1.7b continued running.

## Facts
- Command ran for 156245ms with status ok and no error
- ollama stop qwen3:8b was issued; qwen3:1.7b remained running at 100% CPU with 4 minutes until expiry
- AgentMemory health endpoint queried at t=0: mem::compress (44357 success, 68565 failures), mem::summarize (10046 success, 45142 failures)
- After 150s: mem::compress (44357 success, 68604 failures, avgLatencyMs 16775), mem::summarize (10046 success, 45143 failures, avgLatencyMs 4419)
- Secret token read from /home/davec/.agentmemory/.env for Authorization Bearer header
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval

## Concepts
- AgentMemory health metrics
- function metrics monitoring
- ollama model management
- AgentMemory funcionamiento y métricas

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
