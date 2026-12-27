---
type: CommandRun
title: AgentMemory health check and compress metrics
description: Terminal command queried localhost:3111 health endpoint and analyzed compress log outcomes
resource: agentmemory://observation/obs_mxuekjl9_7530f8431e86
tags: ["AgentMemory", "health check", "function metrics", "compression retry", "LLM compression", "failure rate", "commandrun"]
timestamp: 2026-12-19T12:38:05.613059+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command checked the AgentMemory service health and function metrics, revealing high failure rates for both compress (68,691 failures vs 44,357 successes) and summarize (45,151 failures vs 10,046 successes). Recent log analysis found 144 LLM compression attempts and 149 items retained for compression retry, indicating persistent compression reliability issues. The command was flagged for inline script execution but auto-approved under a saved user approval.

## Facts
- Health endpoint: http://127.0.0.1:3111/agentmemory/health, queried via curl with bearer token from /home/davec/.agentmemory/.env
- mem::compress: 44357 successes, 68691 failures
- mem::summarize: 10046 successes, 45151 failures
- Recent logs show 144 instances of "compress":"llm" and 149 instances of "retained for compression retry"
- Log source: most recent /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log
- Command ran at Sat Dec 19 06:38:05 AM CST 2026; auto-approved after being flagged for script execution via -c flag

## Concepts
- AgentMemory
- health check
- function metrics
- compression retry
- LLM compression
- failure rate

## Files
- `/home/davec/.agentmemory/.env`
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
