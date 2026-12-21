---
type: CommandRun
title: AgentMemory health check reveals OpenAI max_tokens errors
description: Diagnostic command compared function metrics before/after 150s and checked logs
resource: agentmemory://observation/obs_mxuwzef1_4ac1f3bebbae
tags: ["AgentMemory health monitoring", "OpenAI API max_tokens error", "function metrics tracking", "commandrun"]
timestamp: 2026-12-19T21:13:31.837047+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command polled the AgentMemory health endpoint twice (150 seconds apart) to track compression and summarization function metrics, then grepped the service log for compression retry errors. Metrics showed almost no successful compress operations (only +10 over 150s) while failures remained high (~69k). The log revealed repeated OpenAI max_tokens (1024) errors, indicating compression tasks are failing because OpenAI responses are being truncated before generating any content.

## Facts
- Command queried http://127.0.0.1:3111/agentmemory/health at t0 and t150 (150s apart)
- mem::compress: success 45757→45767, failures 69133→69135 (minimal change)
- mem::summarize: success 10204→10204, failures 45198→45198 (no change)
- Logs show recurring error: OpenAI response hit max_tokens (1024) before any content
- Error message suggests: Raise MAX_TOKENS or lower OPENAI_REASONING_EFFORT
- Command read AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env for API auth
- Log path: /home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log
- Command duration: ~195.6 seconds, exit code 0

## Concepts
- AgentMemory health monitoring
- OpenAI API max_tokens error
- function metrics tracking

## Files
- `/home/davec/.agentmemory/.env`
- `/home/davec/data/agentmemory/compose-state/*/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
